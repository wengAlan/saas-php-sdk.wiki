Welcome to the saas-php-sdk wiki!
#  **一、授权**

# 1、获取第三方平台access_token

### 调用例子
```
use Saas\Storage\SaasAuthorizationManager;

$channel = 'Baidu';//(Baidu/Wetchat)
$manger = new SaasAuthorizationManager('Baidu');//实例化
$client_id = '';//第三方平台Key
$ticket = '';//第三方平台服务器推送的 ticket，此 ticket 会定时推送，具体请见“1、 推送ticket协议”。
list($ret, $error)  = $manger->token($ticket,$client_id);//$ret结果，当$ret=null,$error返回的错误信息
 
```
### 返回参数说明

```
$ret = [
    'component_access_token' => 'xxx',//第三方平台access_token
    'expires_in'    => xxx,凭证有效时间，单位：秒       
    'scope'         => '',//拥有的权限说明
];

$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];

```

# 2、获取预授权码pre_auth_code

```
use Saas\Storage\SaasAuthorizationManager;

$channel = 'Baidu';//(Baidu/Wetchat)
$manger = new SaasAuthorizationManager('Baidu');//实例化
$client_id = '';//第三方平台Key
$token = '';//第三方平台access_token
list($ret, $error)  = $manger->pre_auth_code($token ,$client_id);//$ret结果，当$ret=null,$error返回的错误信息
```



### 返回参数说明

```
$ret = [
    'pre_auth_code' => 'xxx',//预授权码
    'expires_in'    => xxx,凭证有效时间，单位：秒，默认20分钟   
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];
```


# 3、获取授权页面链接

```
use Saas\Storage\SaasAuthorizationManager;

$channel = 'Baidu';//(Baidu/Wetchat)
$manger = new SaasAuthorizationManager('Baidu');//实例化
$client_id = 'xxx';//第三方平台Key
$pre_auth_code = 'xxx',//从获取预授权码方法获得
$redirect_uri = 'xxx',//回调用链接
list($ret, $error)  = $manger->authorization($client_id,$pre_auth_code,$redirect_uri);//$ret结果，当$ret=null,$error返回的错误信息
```



### 返回参数说明

```
$ret = [
    'authorization_url' => 'xxx',//授权页面
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];
```

# 4、授权回调，获取授权码 authorization_code

```
授权流程完成后，授权页会自动跳转进入回调地址，并在 URL 参数中返回授权码和过期时间(redirect_url?authorization_code=xxx&expires_in=3600)


```
# 5、获取小程序小程序的access_token

```
use Saas\Storage\SaasAuthorizationManager;

$channel = 'Baidu';//(Baidu/Wetchat)
$manger = new SaasAuthorizationManager('Baidu');//实例化
$token = '';//第三方平台access_token
$authorization_code = 'xxxx',//授权码
list($ret, $error)  = $manger->applets_access_token($token,$authorization_code);

```



### 返回参数说明

```
$ret = [
   'authorizer_access_token'   =>  'xxx',授权小程序的接口调用凭据,小程序的access_token
   'authorizer_refresh_token'  =>  'xxx',接口调用凭据刷新令牌，有效期10年，使用一次后失效，小程序的refresh_token
   'expires_in'                =>   'xxx',access_token的有效期，单位：秒，默认1小时
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];
```

# 6、获取小程序小程序的refresh_token

```
use Saas\Storage\SaasAuthorizationManager;

$channel = 'Baidu';//(Baidu/Wetchat)
$manger = new SaasAuthorizationManager('Baidu');//实例化
$token = 'xxx';//第三方平台access_token
$refresh_token    = 'xxx',//小程序的refresh_token
list($ret, $error)  = $manger->refresh_applets_access_token($token,$refresh_token);

```



### 返回参数说明

```
$ret = [
   'authorizer_access_token'   =>  'xxx',授权小程序的接口调用凭据,小程序的access_token
   'authorizer_refresh_token'  =>  'xxx',接口调用凭据刷新令牌，有效期10年，使用一次后失效，小程序的refresh_token
   'expires_in'                =>   'xxx',access_token的有效期，单位：秒，默认1小时
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];
```


# 7、获取小程序基础信息

```

use Saas\Storage\SaasAuthorizationManager;

$channel = 'Baidu';//(Baidu/Wetchat)
$manger = new SaasAuthorizationManager('Baidu');//实例化
$authorizer_access_token = 'xxx';//小程序access_token
list($ret, $error)  = $manger->get_applets_info($authorizer_access_token );

```



### 返回参数说明

1.  具体返回参数可以参看 此链接 （https://smartprogram.baidu.com/docs/third/pro/）

```
$ret = [
    'app_id'            => '',//小程序的app_id
    'app_name'          =>  '',//小程序名称
    'app_key'           => '',//小程序key
    'app_desc'          =>  '',//小程序描述
    'applets_icon'      => '',//小程序图标
    'qualification'     =>  (obect),//小程序账号对应的主体信息
    'category'          =>  '',//小程序类目信息
    'audit_info'        =>  '',//基本信息审核状态 包括名称，图标，介绍内容的审核状态 只有审核中和审核失败会展示
    'modify_count'      =>  '',//小程序基本信息修改次数信息
    'auth_info'         =>  '',//小程序权限集合信息
    'min_swan_version'  =>  '',//开发者工具最低版本
    'status'            =>  '',//小程序的状态
    'web_status'        =>  ''//小程序的web化开关状态
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];
```
#  **二、模版**

# 8、获取草稿列表

```

use Saas\Storage\SaasStencilManager;

 $component_access_token = 'xxx';
 $page                   = '1'; 默认1
 $page_size             = '100';默认10
 $manger = new SaasStencilManager('Baidu');
 list($ret, $error)  = $manger->draft_list($component_access_token ,$page,$page_size);

```



### 返回参数说明

```

$ret = [
    'count'            => '',//总数
    'draft_list'       =>  '',//草稿列表
    'draft_list.draft_id'     =>''//草稿id
    'draft_list.user_name'    => '',//发布模版操作人
    'draft_list.app_name'     =>'',
    'draft_list.user_version'  =>'',//版本
    'draft_list.user_desc'     =>''//描述
    'draft_list.create_time'   =>'',//时间
    'draft_list.web_status'     =>'',//状态
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];

```

# 9、获取模版列表

```

use Saas\Storage\SaasStencilManager;

 $component_access_token = 'xxx';
 $page                   = '1'; 默认1
 $page_size             = '100';默认10
 $manger = new SaasStencilManager('Baidu');
 list($ret, $error)  = $manger->get_template_list($component_access_token ,$page,$page_size);

```



### 返回参数说明

```

$ret = [
    'count'            => '',//总数
    'template_list'       =>  '',//模版列表
    'template_list. template_id'     =>''//模版id
    'template_list.user_name'    => '',//发布模版操作人
    'template_list.app_name'     =>'',
    'template_list.user_version'  =>'',//版本
    'draft_list.user_desc'     =>''//描述
    'template_list.create_time'   =>'',//时间
    'template_list.web_status'     =>'',//状态
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];

```



# 10、草稿添加成为模版

```

use Saas\Storage\SaasStencilManager;

 $component_access_token  = '';
 $draft_id                 =  xxx;
 $user_desc                = 'xxx';
 $manger = new SaasStencilManager('Baidu');
 list($ret, $error)  = $manger->add_draft_to_template($component_access_token ,$draft_id,$user_desc);
    
```



### 返回参数说明

```

$ret = [
    'result'=>'xxx'
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];

```

# 11、删除模版

```

use Saas\Storage\SaasStencilManager;

  $component_access_token  = '';
  $template_id             =  xxx;
  $manger = new SaasStencilManager('Baidu');
  list($ret, $error)  = $manger->del_template($component_access_token ,$template_id);
      
```

### 返回参数说明

```

$ret = [
    'result'=>'xxx'
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];

```

#  **三、小程序包管理**


# 12、授权小程序上传包

```

use Saas\Storage\SaasAppletsManager;

  $access_token          = '';//授权小程序Token
  $template_id           =  xxx;//模板ID
  $user_desc             =  xxx;//代码描述，开发者可自定义。
  $user_version          =  xxx;//代码版本号，开发者可自定义。
  $ext_json              =  xxx;//第三方自定义的配置
  $manger = new SaasAppletsManager('Baidu');
  list($ret, $error)  = $manger->upload ( $access_token, $template_id, $user_desc, $user_version, $ext_json);
      
```

### 返回参数说明

```

$ret = [
    'result'=>'xxx' //(true/false)
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];

```

# 13、授权小程序提交审核

```

use Saas\Storage\SaasAppletsManager;

  $access_token          = '';//授权小程序Token
  $content           =  xxx;//送审秒速
  $package_id             =  xxx;//包id
  $remark          =  xxx;//备注
  $manger = new SaasAppletsManager('Baidu');
  list($ret, $error)  = $manger->submit_audit ( $access_token, $content , $package_id ,$remark, $feedback_info = null ,$feedback_stuff = null)
```

### 返回参数说明

```

$ret = [
    'result'=>'xxx'//(true/false)
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];

```

# 14、授权小程序发布

```

use Saas\Storage\SaasAppletsManager;

  $access_token          = '';//授权小程序Token
  $package_id              =  xxx;//包id (百度是必须的)
  $manger = new SaasAppletsManager('Baidu');
  list($ret, $error)  = $manger->release ( $access_token, $package_id);
      
```

### 返回参数说明

```

$ret = [
    'result'=>'xxx'//(true/false)
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];

```



# 15、授权小程序回滚包

```

use Saas\Storage\SaasAppletsManager;

  $access_token          = '';//授权小程序Token
  $package_id              =  xxx;//包id (百度是必须的)
  $manger = new SaasAppletsManager('Baidu');
  list($ret, $error)  = $manger->rollback ( $access_token, $package_id);
      
```

### 返回参数说明

```

$ret = [
    'result'=>'xxx'
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];

```

# 16、授权小程序撤销审核

```

use Saas\Storage\SaasAppletsManager;

  $access_token          = '';//授权小程序Token
  $package_id              =  xxx;//包id (百度是必须的)
  $manger = new SaasAppletsManager('Baidu');
  list($ret, $error)  = $manger->cancle_review ( $access_token, $package_id);
      
```

### 返回参数说明

```

$ret = [
    'result'=>'xxx'
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];

```

# 17、获取小程序包列表

```

use Saas\Storage\SaasAppletsManager;

  $access_token          = '';//授权小程序Token
  $package_id              =  xxx;//包id (百度是必须的)
  list($ret, $error)  = $manger->get_package_list ( $access_token);
      
```

### 返回参数说明

```

$ret = [
    'page_list'=>[

     [
          'version' => '1.0.1.0'  //版本
          'remark' => ''          //备注
          'msg' => ''              //审核信息
          'committer' => ''  //提交者
          'status' =>  3                //状态 （1=>线上版本,3=> 开发版本,4=>审核中,5=>审核失败,6=>审核通过,8=>回滚中）
          'commit_time' => '2020/01/06 09:45:49'  //状态时间
          'version_desc' => '测试上传包'          //用户提交备注
          'package_id' => 464564                //包id
          'template_id' => 13252                //模版id,
           "upload_status": 0,                  //当大于0则，表示还在上传中 （1=>上传中,3=>上传失败）
           "upload_status_desc": ""            //包上传状态描述

    ],
   


]
 
    
];
$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];

```

# 18、获取小程序包详情

```

use Saas\Storage\SaasAppletsManager;

  $access_token          = '';//授权小程序Token
  $type              =  xxx;//包类型 (小程序状态，不指定package_id的情况下默认是线上版本)
  $package_id              =  xxx;//包id (代码包id)
  list($ret, $error)  = $manger->get_package_list ( $access_token);
      
```

### 返回参数说明

```

$ret =  [
          'version' => '1.0.1.0'  //版本
          'remark' => ''          //备注
          'msg' => ''              //审核信息
          'committer' => ''  //提交者
          'status' =>  3                //状态 （1=>线上版本,3=> 开发版本,4=>审核中,5=>审核失败,6=>审核通过,8=>回滚中）
          'commit_time' => '2020/01/06 09:45:49'  //状态时间
          'version_desc' => '测试上传包'          //用户提交备注
          'package_id' => 464564                //包id
          'template_id' => 13252                //模版id,
          
    ];

$error = [
    'errno' => 'xxx',//错误码
    'msg'   => 'xxx',//错误信息
];

```
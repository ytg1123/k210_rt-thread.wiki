Welcome to the k210_rt-thread wiki!
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8" />
<meta http-equiv="X-UA-Compatible" content="IE=edge"/>
<title>K210 rt-thread ビルド解説 - vivid-rtos - Redmine</title>
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<meta name="description" content="Redmine" />
<meta name="keywords" content="issue,bug,tracker" />
<meta name="csrf-param" content="authenticity_token" />
<meta name="csrf-token" content="vOSrbUbDZzT2DbDQ/niHTQakZXu5iCB1eTnvW/fs4l0rlLOKsRzo5ik5R5iJo5uwHoNR62AZNjXphOTc1SY/Kg==" />
<link rel='shortcut icon' href='/favicon.ico' />
<link rel="stylesheet" media="all" href="/stylesheets/jquery/jquery-ui-1.11.0.css" />
<link rel="stylesheet" media="all" href="/stylesheets/application.css" />
<link rel="stylesheet" media="all" href="/stylesheets/responsive.css" />

<script src="/javascripts/jquery-1.11.1-ui-1.11.0-ujs-3.1.4.js"></script>
<script src="/javascripts/application.js"></script>
<script src="/javascripts/responsive.js"></script>
<script>
//<![CDATA[
$(window).load(function(){ warnLeavingUnsaved('このページから移動すると、保存されていないデータが失われます。'); });
//]]>
</script>


<link rel="stylesheet" media="screen" href="/plugin_assets/redmine_dmsf/stylesheets/dmsf.css" /> <script src="/javascripts/redmine_extensions/blocking_namespace.js"></script><script src="/javascripts/redmine_extensions/blocking_schedule.js"></script><script src="/javascripts/redmine_extensions/blocking_module.js"></script><script src="/javascripts/redmine_extensions/blocking_polyfill.js"></script><script src="/javascripts/redmine_extensions/blocking_render.js"></script><script src="/javascripts/redmine_extensions/blocking_utils.js"></script><script src="/javascripts/redmine_extensions/blocking_dynamic_loading.js"></script><script src="/javascripts/redmine_extensions/easy_togglers.js"></script><script src="/javascripts/redmine_extensions/jquery.entityarray.js"></script><script src="/javascripts/redmine_extensions/render_polyfill.js"></script><script src="/javascripts/redmine_extensions/redmine_extensions.js"></script> <!-- rb_include_scripts -->
<link rel="stylesheet" media="screen" href="/plugin_assets/redmine_backlogs/stylesheets/jquery/jquery.jqplot.min.css" />
<script src="/plugin_assets/redmine_backlogs/javascripts/jquery/jquery.jqplot/jquery.browser.js"></script>
<script src="/plugin_assets/redmine_backlogs/javascripts/jquery-migrate-1.2.1.js"></script>
<script src="/plugin_assets/redmine_backlogs/javascripts/jquery/jquery.verticalfix-min.js"></script>
<!--[if IE]>
<script src="/plugin_assets/redmine_backlogs/javascripts/jquery/jquery.jqplot/excanvas.js"></script>
<![endif]-->
<script src="/plugin_assets/redmine_backlogs/javascripts/jquery/jquery.jqplot/jquery.jqplot.js"></script>
<script src="/plugin_assets/redmine_backlogs/javascripts/jquery/jquery.jqplot/plugins/jqplot.highlighter.js"></script>
<script src="/plugin_assets/redmine_backlogs/javascripts/jquery/jquery.jqplot/plugins/jqplot.canvasTextRenderer.min.js"></script>
<script src="/plugin_assets/redmine_backlogs/javascripts/jquery/jquery.jqplot/plugins/jqplot.canvasAxisTickRenderer.min.js"></script>
<script src="/plugin_assets/redmine_backlogs/javascripts/jquery/jquery.jqplot/plugins/jqplot.enhancedLegendRenderer.min.js"></script>
<script src="/plugin_assets/redmine_backlogs/javascripts/jquery/jquery.jqplot/plugins/jqplot.dateAxisRenderer.min.js"></script>
<script src="/plugin_assets/redmine_backlogs/javascripts/jquery/jquery.cookie.js"></script>


<script src="/plugin_assets/redmine_backlogs/javascripts/common.js"></script>
<script type="text/javascript"
        src="/rb/server_variables.js">
</script>
<script src="/plugin_assets/redmine_backlogs/javascripts/burndown.js"></script>
 <link rel="stylesheet" media="all" href="/plugin_assets/wiki_external_filter/stylesheets/wiki_external_filter.css" /><script src="/plugin_assets/wiki_external_filter/javascripts/css_browser_selector.js"></script>
<script src="/plugin_assets/wiki_external_filter/javascripts/flowplayer.min.js"></script>
<!-- page specific tags -->
  <script src="/javascripts/attachments.js"></script>
</head>
<body class="project-vivid-rtos controller-wiki action-show">

<div id="wrapper">

<div class="flyout-menu js-flyout-menu">


        <div class="flyout-menu__search">
            <form action="/projects/vivid-rtos/search" accept-charset="UTF-8" method="get"><input name="utf8" type="hidden" value="&#x2713;" />
            <input type="hidden" name="wiki_pages" value="1" />
            <label class="search-magnifier search-magnifier--flyout" for="flyout-search">&#9906;</label>
            <input type="text" name="q" id="flyout-search" class="small js-search-input" placeholder="検索" />
</form>        </div>

        <div class="flyout-menu__avatar flyout-menu__avatar--no-avatar">
            <a class="user active" href="/users/178">Zuiki_tagashira</a>
        </div>

        <h3>プロジェクト</h3>
        <span class="js-project-menu"></span>

    <h3>全般</h3>
    <span class="js-general-menu"></span>

    <span class="js-sidebar flyout-menu__sidebar"></span>

    <h3>プロフィール</h3>
    <span class="js-profile-menu"></span>

</div>

<div id="wrapper2">
<div id="wrapper3">
<div id="top-menu">
    <div id="account">
        <ul><li><a class="work-time" href="/work_time/index/K210_rt-thread_%E3%83%93%E3%83%AB%E3%83%89%E8%A7%A3%E8%AA%AC">工数</a></li><li><a class="my-account" href="/my/account">個人設定</a></li><li><a class="logout" rel="nofollow" data-method="post" href="/logout">ログアウト</a></li></ul>    </div>
    <div id="loggedas">ログイン中： <a class="user active" href="/users/178">Zuiki_tagashira</a></div>
    <ul><li><a class="home" href="/">ホーム</a></li><li><a class="my-page" href="/my/page">マイページ</a></li><li><a class="projects" href="/projects">プロジェクト</a></li><li><a class="icon icon-stats easy-gantt" href="/easy_gantt?set_filter=0">ガントチャート</a></li><li><a class="rb-statistics" href="/rb/statistics">スクラム統計</a></li><li><a class="help" href="https://www.redmine.org/guide">ヘルプ</a></li></ul></div>

<div id="header">

    <a href="#" class="mobile-toggle-button js-flyout-menu-toggle-button"></a>

    <div id="quick-search">
        <form action="/projects/vivid-rtos/search" accept-charset="UTF-8" method="get"><input name="utf8" type="hidden" value="&#x2713;" />
        <input type="hidden" name="wiki_pages" value="1" />
        <label for='q'>
          <a accesskey="4" href="/projects/vivid-rtos/search">検索</a>:
        </label>
        <input type="text" name="q" id="q" size="20" class="small" accesskey="f" />
</form>        <span class="jump-box-arrow"></span><select name="project_quick_jump_box" id="project_quick_jump_box" onchange="if (this.value != &#39;&#39;) { window.location = this.value; }"><option value=''>プロジェクトへ移動...</option><option value="" disabled="disabled">---</option><option value="/projects/amuzy-vividnoder58-01?jump=wiki">Amuzy - vividnodeR58-01</option><option value="/projects/amuzy-vividnoder58-01-amuzy-zuiki?jump=wiki">&nbsp;&nbsp;&#187; Amuzy - vividnodeR58-01(Amuzy-Zuiki)</option><option value="/projects/amuzy-vividnoder58-01-intra?jump=wiki">&nbsp;&nbsp;&#187; Amuzy - vividnodeR58-01(社内)</option><option value="/projects/amuzy-vividnoder58-01-develop?jump=wiki">&nbsp;&nbsp;&#187; Amuzy - vividnodeR58-01(社内develop)</option><option value="/projects/amuzy-arcade?jump=wiki">&nbsp;&nbsp;&#187; Amuzy Arcade(仮)（Allwinner-Zuiki）</option><option value="/projects/astro-segatoys-zuiki?jump=wiki">Astro(Segatoys - Zuiki)</option><option value="/projects/astro-zuiki-soft?jump=wiki">Astro(社内Soft)</option><option value="/projects/chimera-all?jump=wiki">CHIMERA</option><option value="/projects/chimera_sw_devel?jump=wiki">&nbsp;&nbsp;&#187; Chimera-sw-devel（Allwinner-Zuiki）</option><option value="/projects/chimera?jump=wiki">&nbsp;&nbsp;&#187; キメラプロジェクト</option><option value="/projects/gamegearmicro-soft?jump=wiki">GGM(社内Soft)</option><option value="/projects/ggm-intra?jump=wiki">GGM(社内共通) </option><option value="/projects/indiana_?jump=wiki">Indiana</option><option value="/projects/indiana-intra-dev?jump=wiki">&nbsp;&nbsp;&#187; Indiana(社内develop)</option><option value="/projects/k210-aifrutech-zuiki?jump=wiki">K210 (Aifrutech - Zuiki)</option><option value="/projects/lanterna-panasonic-zuiki?jump=wiki">Lanterna(Panasonic - Zuiki)</option><option value="/projects/lanterna-zuiki?jump=wiki">Lanterna(社内)</option><option value="/projects/lanterna-develop?jump=wiki">Lanterna(社内develop)</option><option value="/projects/lanterna2-panasonic-zuiki?jump=wiki">Lanterna2(Panasonic - Zuiki)</option><option value="/projects/lanterna2-develop?jump=wiki">Lanterna2(社内develop)</option><option value="/projects/mr100?jump=wiki">MR100プロジェクト(仮)</option><option value="/projects/moon-zuiki-aw?jump=wiki">Moon (Zuiki - Allwinner)</option><option value="/projects/moon?jump=wiki">Moon(社内)</option><option value="/projects/moon-intra-dev?jump=wiki">Moon(社内develop)</option><option value="/projects/foxconn_arcade-zuiki-aw?jump=wiki">SF001 (Zuiki - Allwinner)</option><option value="/projects/sf001-intra?jump=wiki">SF001(社内)</option><option value="/projects/sharp-alexa-speaker-soft?jump=wiki">Sharp Alexa Speaker(社内Soft)</option><option value="/projects/sharp-alexa-speaker-common?jump=wiki">Sharp Alexa Speaker(社内共通)</option><option value="/projects/satv-sh-devel?jump=wiki">Sharp Android TV(Sharp-Zuiki) - devel</option><option value="/projects/satv-sup?jump=wiki">Sharp Android TV(Sharp-Zuiki) - sup</option><option value="/projects/satv-devel?jump=wiki">Sharp Android TV(瑞起社内用)</option><option value="/projects/software-team?jump=wiki">Software Team</option><option value="/projects/vf1-software-debug?jump=wiki">VF1(Software Debug)</option><option value="/projects/vf1-zuiki?jump=wiki">VF1(社内)</option><option value="/projects/vivid?jump=wiki">VividLinux</option><option value="/projects/microgamegear-develop?jump=wiki">microGameGear(社内develop)</option><option value="/projects/vivid-rtos?jump=wiki" selected="selected">vivid-rtos</option><option value="/projects/uei-remotecontroller-zuiki?jump=wiki">86PA(社内)</option><option value="/projects/uei-remotecontroller-develop?jump=wiki">86PA(社内develop)</option><option value="/projects/voicerecognitionremotecontrol-develop?jump=wiki">VoiceRecognitionRemoteControl(社内develop)</option><option value="/projects/dengo-2020-soft?jump=wiki">電車でGoリピート(社内Soft)</option></select>
    </div>

    <h1><span class="current-project">vivid-rtos</span></h1>

    <div id="main-menu" class="tabs">
        <ul><li><a class="overview" href="/projects/vivid-rtos">概要</a></li><li><a class="activity" href="/projects/vivid-rtos/activity">活動</a></li><li><a class="roadmap" href="/projects/vivid-rtos/roadmap">ロードマップ</a></li><li><a class="rb-master-backlogs" href="/rb/master_backlog/vivid-rtos">バックログ</a></li><li><a class="rb-releases" href="/rb/releases/vivid-rtos">リリース</a></li><li><a class="issues" href="/projects/vivid-rtos/issues">チケット</a></li><li><a accesskey="7" class="new-issue" href="/projects/vivid-rtos/issues/new">新しいチケット</a></li><li><a class="calendar" href="/projects/vivid-rtos/issues/calendar">カレンダー</a></li><li><a class="news" href="/projects/vivid-rtos/news">ニュース</a></li><li><a class="documents" href="/projects/vivid-rtos/documents">文書</a></li><li><a class="wiki selected" href="/projects/vivid-rtos/wiki">Wiki</a></li><li><a class="files" href="/projects/vivid-rtos/files">ファイル</a></li><li><a class="settings" href="/projects/vivid-rtos/settings">設定</a></li></ul>
        <div class="tabs-buttons" style="display:none;">
            <button class="tab-left" onclick="moveTabLeft(this); return false;"></button>
            <button class="tab-right" onclick="moveTabRight(this); return false;"></button>
        </div>
    </div>
</div>

<div id="main" class="">
    <div id="sidebar">
          
<h3>Wiki</h3>
<ul>
  <li><a href="/projects/vivid-rtos/wiki">メインページ</a></li>
  <li><a href="/projects/vivid-rtos/wiki/index">索引(名前順)</a></li>
  <li><a href="/projects/vivid-rtos/wiki/date_index">索引(日付順)</a></li>
</ul>


        
    </div>

    <div id="content">
        
        <div class="contextual">
<a class="icon icon-add" data-remote="true" href="/projects/vivid-rtos/wiki/new">新しいWikiページ</a>
  <a class="icon icon-edit" accesskey="e" href="/projects/vivid-rtos/wiki/K210_rt-thread_%E3%83%93%E3%83%AB%E3%83%89%E8%A7%A3%E8%AA%AC/edit">編集</a>
  <a class="wiki_page-434-watcher icon icon-fav-off" data-remote="true" rel="nofollow" data-method="post" href="/watchers/watch?object_id=434&amp;object_type=wiki_page">ウォッチ</a>
  <a class="icon icon-lock" rel="nofollow" data-method="post" href="/projects/vivid-rtos/wiki/K210_rt-thread_%E3%83%93%E3%83%AB%E3%83%89%E8%A7%A3%E8%AA%AC/protect?protected=1">ロック</a>
  
  <a class="icon icon-move" href="/projects/vivid-rtos/wiki/K210_rt-thread_%E3%83%93%E3%83%AB%E3%83%89%E8%A7%A3%E8%AA%AC/rename">名前変更</a>
  
<a class="icon icon-history" href="/projects/vivid-rtos/wiki/K210_rt-thread_%E3%83%93%E3%83%AB%E3%83%89%E8%A7%A3%E8%AA%AC/history">履歴</a>
</div>

<p class="breadcrumb"><a href="/projects/vivid-rtos/wiki/Wiki">Wiki</a> » <a href="/projects/vivid-rtos/wiki/%E5%80%8B%E4%BA%BA%E3%83%A1%E3%83%A2">個人メモ</a> » <a href="/projects/vivid-rtos/wiki/%E7%94%B0%E9%A0%AD">田頭</a> » </p>


<div class="wiki wiki-page">
  <a name="K210-rt-thread-ビルド解説"></a>
<h1 >K210 rt-thread ビルド解説<a href="#K210-rt-thread-ビルド解説" class="wiki-anchor">&para;</a></h1>


	<p>※ソースPATH：<br /><a class="external" href="http://157.7.129.177:11080/taga/k210-rt-thread">http://157.7.129.177:11080/taga/k210-rt-thread</a><br />$ git clone <a class="email" href="mailto:git@gitlab.vividnode.com">git@gitlab.vividnode.com</a>:taga/k210-rt-thread.git<br />$ cd k210-rt-thread/</p>


	<p>■rtthread/k210_maixのビルド手順<br />※MAiX M1DOCK 及びBIT向けです<br />※IPAフォント対応のソース<br />※k210-rt-thread/bsp/k210_maix_bit.kpu3.ipa<br />$ cd bsp/k210_maix_bit.kpu3.ipa</p>


	<p>※ソース中で指定されている記号については以下フォントを使い生成している<br />FontAwesome5-Solid+Brands+Regular.woff<br /><a class="external" href="https://webllica.com/search-font-awesome-icon-by-japanese/">https://webllica.com/search-font-awesome-icon-by-japanese/</a></p>


<pre>

※ビルドについて

$ cd bsp/k210_maix_bit.kpu3.ipa
$ rm -rf build/*
$ ./bld.sh

</pre>

	<p>※kpu3ではSRAMを3MByte以上使うので上記２個を含ませると不具合が出る<br />$ tar xvzfp fft_lcd_MAiXDOCK.tar.bz2<br />$ tar xvzfp kpu3.tar.bz2</p>


	<p>■slab allocator implementationのオーバーヘッドが大きい対策<br />$ cp defconfig_ov5640_lvgl .config<br />$ scons --menuconfig</p>


	<p>※kpu3でのSRAMを3MByte以上使う場合のSRAM不足で動作不良となる<br />※結局、slab allocatorを使わずにsmall Memory Algorithmに変更した<br />※多少不安定ではある</p>


	<p>k210-rt-thread Kernel > Memory Management > Dynamic Memory Management > Small Memory Algorithm</p>


	<p>■msh command memory表示コマンド追加<br />※以下ソース改造<br />k210-rt-thread/components/finsh/msh_file.c</p>


	<p>■ビルドスクリプト/python　”rtconfig.py”<br />※k210系rtthreadが使うビルド環境設定スクリプト<br />　CFLASGやLINK指示などを指定する</p>


	<p>※mcmodelについて詳細は以下URLに記載されているがrisc-v特有の設定となっている<br />[[<a class="external" href="https://www.sifive.com/blog/all-aboard-part-4-risc-v-code-models">https://www.sifive.com/blog/all-aboard-part-4-risc-v-code-models</a>]]</p>


	<p>rtconfig.pyの45行目付近（以下）<br />    DEVICE  = ' -mcmodel=medany -march=rv64imafdc -mabi=lp64d'</p>


	<p>■ビルドスクリプト”bld.sh”</p>


<pre>

#!/bin/bash

[ -e rtthread.bin ] &#38;&#38; rm rtthread.bin
[ -e rtthread.elf ] &#38;&#38; rm rtthread.elf
#toolchain="kendryte" 

        export LD_LIBRARY_PATH=/opt/k210/8.3.0-1.1/bin:$LD_LIBRARY_PATH
        export RTT_EXEC_PATH=/opt/k210/8.3.0-1.1/bin
elif [ $toolchain = "gnu8.2.0-2.2-20190521" ]; then
elif [ $toolchain = "gnu8.2.0-2.2-20210118" ]; then
        export LD_LIBRARY_PATH=/opt/gnu-mcu-eclipse/riscv-none-gcc/8.2.0-2.2-20210118-0222/bin:$LD_LIBRARY_PATH
        export RTT_EXEC_PATH=/opt/gnu-mcu-eclipse/riscv-none-gcc/8.2.0-2.2-20210118-0222/bin
fi

scons --menuconfig
source ~/.env/env.sh
pkgs --update
scons -c
scons 2&gt;&#38;1 | tee out
cp rtthread.bin rtthread.maixdock.bin

</pre>

	<p>■rtthread scons --menuconfig の注意事項</p>


<pre>

※ボードの\選択をすることMAIXM1DOCKかBITのいずれか
MAIX Board Selection for You Use (use MAIXM1DOCK)  ---&gt;

※RT-Threadに組み込まれたMicroPythonは選択してはいけない
※このソースではh/wデバイスが使えない事とモジュールが使えないので使う意味が無い

RT-Thread online packages  ---&gt;
　language packages  ---&gt;
　　[ ] MicroPython: A lean and efficient Python implementation for

※kendryte k210 demo packageソースは選択してはいけない
※kendryte k210 demo packageソースはkendryte_sdk環境で動作するものでありrtthreadでは動作しない

RT-Thread online packages  ---&gt;
　　　　miscellaneous packages  ---&gt;
 [ ] kendryte k210 demo package  ----

</pre>

	<p>■rtthread/bsp/k210_maix_dock.kpu3.tstのビルド 説明</p>


	<p>$ cd $HOME<br />$ cd rt-thread/bsp/k210_maix_dock.kpu3.tst/<br /><pre>

1)Kconfig
※fft_lcd_MAiXはマイク入力をfft変換しそれをLCD表示するアプリ
※以下の様に"fft_lcd_MAiX/Kconfig"を追記する

source "fft_lcd_MAiX/Kconfig" 
source "$RTT_DIR/Kconfig" 
source "$PKGS_DIR/Kconfig" 
</pre></p>


<pre>

2)fft_lcd_MAiXの中身
※fft_lcd_MAiX/Kconfigでは以下の様にボード選択をする

menuconfig BSP_USING_MAIX
    choice
        prompt "MAIX Board Selection for You Use" 
        default BSP_USING_MAIXBIT
        config BSP_USING_MAIXBIT
            bool "use MAIXBIT" 
        config BSP_USING_MAIXM1DOCK
            bool "use MAIXM1DOCK" 
    endchoice

</pre><br /><pre>

3)fft_lcd_MAiX/SConscriptの中身
※以下の様にビルド指示を設定している

# RT-Thread building script for component

from building import *

cwd     = GetCurrentDir()
src = Glob('*.c')
CPPPATH = [cwd]

group = DefineGroup('fft_lcd_MAiX', src, depend = [''], CPPPATH = CPPPATH)

objs = [group]

list = os.listdir(cwd)

for item in list:
    if os.path.isfile(os.path.join(cwd, item, 'SConscript')):
        objs = objs + SConscript(os.path.join(item, 'SConscript'))

Return('objs')
</pre><br /><pre>

4)board_config.h
※LCDの種別設定等を設定してる
■rtthread/k210_maix_dock.kpu3.tstのビルド手順
※MAiX　M1DOCK 及びBIT向けです

$ cd $HOME
$ cd rt-thread/bsp/k210_maix_dock.kpu3.tst/

&lt;pre&gt;

#!/bin/bash

[ -e rtthread.bin ] &#38;&#38; rm rtthread.bin
[ -e rtthread.elf ] &#38;&#38; rm rtthread.elf
#toolchain="kendryte" 

        export LD_LIBRARY_PATH=/opt/k210/8.3.0-1.1/bin:$LD_LIBRARY_PATH
        export RTT_EXEC_PATH=/opt/k210/8.3.0-1.1/bin
elif [ $toolchain = "gnu8.2.0-2.2-20190521" ]; then
elif [ $toolchain = "gnu8.2.0-2.2-20210118" ]; then
        export LD_LIBRARY_PATH=/opt/gnu-mcu-eclipse/riscv-none-gcc/8.2.0-2.2-20210118-0222/bin:$LD_LIBRARY_PATH
        export RTT_EXEC_PATH=/opt/gnu-mcu-eclipse/riscv-none-gcc/8.2.0-2.2-20210118-0222/bin
fi

scons --menuconfig
source ~/.env/env.sh
pkgs --update
scons -c
scons 2&gt;&#38;1 | tee out
cp rtthread.bin rtthread.maixdock.bin

&lt;/pre&gt;

■rtthread scons --menuconfig の注意事項

&lt;pre&gt;

※ボードの\選択をすることMAIXM1DOCKかBITのいずれか
MAIX Board Selection for You Use (use MAIXM1DOCK)  ---&gt;

※RT-Threadに組み込まれたMicroPythonは選択してはいけない
※このソースではh/wデバイスが使えない事とモジュールが使えないので使う意味が無い

RT-Thread online packages  ---&gt;
　language packages  ---&gt;
　　[ ] MicroPython: A lean and efficient Python implementation for

※kendryte k210 demo packageソースは選択してはいけない
※kendryte k210 demo packageソースはkendryte_sdk環境で動作するものでありrtthreadでは動作しない

RT-Thread online packages  ---&gt;
　　　　miscellaneous packages  ---&gt;
 [ ] kendryte k210 demo package  ----

&lt;/pre&gt;

■rtthread/k210_maix_dock.kpu3.tstのビルド説明

$ cd $HOME
$ cd rt-thread/bsp/k210_maix_dock.kpu3.tst/
&lt;pre&gt;

1)Kconfig
※fft_lcd_MAiXはマイク入力をfft変換しそれをLCD表示するアプリ
※以下の様に"fft_lcd_MAiX/Kconfig"を追記する

source "fft_lcd_MAiX/Kconfig" 
source "$RTT_DIR/Kconfig" 
source "$PKGS_DIR/Kconfig" 
&lt;/pre&gt;

&lt;pre&gt;

2)fft_lcd_MAiXの中身
※fft_lcd_MAiX/Kconfigでは以下の様にボード選択をする

menuconfig BSP_USING_MAIX
    choice
        prompt "MAIX Board Selection for You Use" 
        default BSP_USING_MAIXBIT
        config BSP_USING_MAIXBIT
            bool "use MAIXBIT" 
        config BSP_USING_MAIXM1DOCK
            bool "use MAIXM1DOCK" 
    endchoice

&lt;/pre&gt;
&lt;pre&gt;

3)fft_lcd_MAiX/SConscriptの中身
※以下の様にビルド指示を設定している

# RT-Thread building script for component

from building import *

cwd     = GetCurrentDir()
src = Glob('*.c')
CPPPATH = [cwd]

group = DefineGroup('fft_lcd_MAiX', src, depend = [''], CPPPATH = CPPPATH)

objs = [group]

list = os.listdir(cwd)

for item in list:
    if os.path.isfile(os.path.join(cwd, item, 'SConscript')):
        objs = objs + SConscript(os.path.join(item, 'SConscript'))

Return('objs')
&lt;/pre&gt;
&lt;pre&gt;

4)board_config.h
※LCDの種別設定等を設定してる

#ifndef _BOARD_CONFIG_
#define _BOARD_CONFIG_

#define  OV5640             0
#define  OV2640             1

#define  BOARD_KD233        0
#define  BOARD_LICHEEDAN    1
#define  BOARD_K61          0

#if (OV5640 &#38;&#38; OV2640) || (!OV5640 &#38;&#38; !OV2640)
#error ov sensor only choose one
#endif

#if (BOARD_LICHEEDAN &#38;&#38; BOARD_KD233) || (BOARD_LICHEEDAN &#38;&#38; BOARD_K61) || (BOARD_K61 &#38;&#38; BOARD_KD233) || (!BOARD_LICHEEDAN &#38;&#38; !BOARD_KD233 &#38;&#38; !BOARD_K61)
#error board only choose one
#endif

#endif

&lt;/pre&gt;

■fft_lcd_MAiX/main.cの説明
※MAiXボードではBIT/DOCKでI2Sポート（マイク入力ポート）番号が違ってる
※以下の様にボードタイプで識別している

#ifdef BSP_USING_MAIXBIT
    fpioa_set_function(20, FUNC_I2S0_IN_D0);
    fpioa_set_function(19, FUNC_I2S0_WS);
    fpioa_set_function(18, FUNC_I2S0_SCLK);
#elf BSP_USING_MAIXM1DOCK
    fpioa_set_function(20, FUNC_I2S0_IN_D0);
    fpioa_set_function(30, FUNC_I2S0_WS);
    fpioa_set_function(32, FUNC_I2S0_SCLK);
#else
    fpioa_set_function(20, FUNC_I2S0_IN_D0);
    fpioa_set_function(30, FUNC_I2S0_WS);
    fpioa_set_function(32, FUNC_I2S0_SCLK);
#endif

※mshコマンドとしてfft_lcdとfft_lcd_stopの２コマンドを実装している
※制限：このコマンドではfft_lcdでthread起動しているがfft_lcd_stopコマンドでmshに戻り切れていないので終了はリセット実行か電源リセット。

MSH_CMD_EXPORT(fft_lcd,start fft_lcd thread);
MSH_CMD_EXPORT(fft_lcd_stop,stop fft_lcd thread);

※起動時、自動起動のコマンドとして実行させるには以下を追加する

INIT_APP_EXPORT(fft_lcd);  

■applicationsフォルダの説明
※ここにはcamera_testコマンドを実装している、camera_testコマンド実行でcamera撮影でーたをLCDに随時表示する
※cam_stopでコマンドが停止する

※起動時、自動起動のコマンドとして実行させるには以下を追加する

INIT_APP_EXPORT(camera_test);  

#ifndef _BOARD_CONFIG_
#define _BOARD_CONFIG_

#define  OV5640             0
#define  OV2640             1

#define  BOARD_KD233        0
#define  BOARD_LICHEEDAN    1
#define  BOARD_K61          0

#if (OV5640 &#38;&#38; OV2640) || (!OV5640 &#38;&#38; !OV2640)
#error ov sensor only choose one
#endif

#if (BOARD_LICHEEDAN &#38;&#38; BOARD_KD233) || (BOARD_LICHEEDAN &#38;&#38; BOARD_K61) || (BOARD_K61 &#38;&#38; BOARD_KD233) || (!BOARD_LICHEEDAN &#38;&#38; !BOARD_KD233 &#38;&#38; !BOARD_K61)
#error board only choose one
#endif

#endif

</pre>

	<p>■fft_lcd_MAiX/main.cの説明<br />※MAiXボードではBIT/DOCKでI2Sポート（マイク入力ポート）番号が違ってる<br />※以下の様にボードタイプで識別している</p>


	<p>#ifdef BSP_USING_MAIXBIT<br />    fpioa_set_function(20, FUNC_I2S0_IN_D0);<br />    fpioa_set_function(19, FUNC_I2S0_WS);<br />    fpioa_set_function(18, FUNC_I2S0_SCLK);<br />#elf BSP_USING_MAIXM1DOCK<br />    fpioa_set_function(20, FUNC_I2S0_IN_D0);<br />    fpioa_set_function(30, FUNC_I2S0_WS);<br />    fpioa_set_function(32, FUNC_I2S0_SCLK);<br />#else<br />    fpioa_set_function(20, FUNC_I2S0_IN_D0);<br />    fpioa_set_function(30, FUNC_I2S0_WS);<br />    fpioa_set_function(32, FUNC_I2S0_SCLK);<br />#endif</p>


	<p>※mshコマンドとしてfft_lcdとfft_lcd_stopの２コマンドを実装している<br />※制限：このコマンドではfft_lcdでthread起動しているがfft_lcd_stopコマンドでmshに戻り切れていないので終了はリセット実行か電源リセット。</p>


	<p>MSH_CMD_EXPORT(fft_lcd,start fft_lcd thread);<br />MSH_CMD_EXPORT(fft_lcd_stop,stop fft_lcd thread);</p>


	<p>※起動時、自動起動のコマンドとして実行させるには以下を追加する</p>


	<p>INIT_APP_EXPORT(fft_lcd);</p>


	<p>■自動起動について</p>


<pre>

※rtthreadで特定コマンドを自動起動したい場合

MSH_CMD_EXPORTをINIT_APP_EXPORTに置き換える事で自動起動が可能になる

※例えば以下ソースの最終行を以下記述の様に変更する事で自動起動コマンドに変える事が可能

例1）
rt-thread/bsp/k210_maix_dock.kpu3/kpu3/kpu3.c
rt-thread/bsp/k210_maix_bit.kpu3/kpu3/kpu3.c

//INIT_APP_EXPORT(kpu_v3);
MSH_CMD_EXPORT(kpu_v3,start kpu_v3 thread);
MSH_CMD_EXPORT(kpu_v3_stop,stop kpu_v3 thread);

例2）
rt-thread/bsp/k210_maix_dock.kpu3/k210_mmd/k210.c
rt-thread/bsp/k210_maix_bit.kpu3/k210_mmd/k210.c
//INIT_APP_EXPORT(k210_mmd);
MSH_CMD_EXPORT(k210_mmd,start k210_mmd thread);
MSH_CMD_EXPORT(k210_mmd_stop,stop k210_mmd thread);

※重要事項：INIT_APP_EXPORTマクロは該当bspソース中で唯一のソース箇所でのみ有効
　自動実行コマンドを複数箇所ソースで設定するとrtthread自体が起動できなくなる。
　自動実行コマンドは一つしか有効にできない。

※重要事項２：INIT_ENV_EXPORTというマクロが別に用意されている
　参照→applications/mnt.c
　これはOS起動時にsdcard等のマウントを自動的に実行するものでINIT_APP_EXPORTマクロとは違うもの
　INIT_ENV_EXPORT(mnt_init);

</pre>

	<p>■applicationsフォルダの説明<br />※ここにはcamera_testコマンドを実装している、camera_testコマンド実行でcamera撮影でーたをLCDに随時表示する<br />※cam_stopでコマンドが停止する</p>


	<p>※起動時、自動起動のコマンドとして実行させるには以下を追加する</p>


	<p>INIT_APP_EXPORT(camera_test);</p>
</div>




<div id="wiki_add_attachment">
<p><a onclick="$(&#39;#add_attachment_form&#39;).show(); return false;" id="attach_files_link" href="/projects/vivid-rtos/wiki/K210_rt-thread_%E3%83%93%E3%83%AB%E3%83%89%E8%A7%A3%E8%AA%AC">新しいファイル</a></p>
<form id="add_attachment_form" style="display:none;" enctype="multipart/form-data" action="/projects/vivid-rtos/wiki/K210_rt-thread_%E3%83%93%E3%83%AB%E3%83%89%E8%A7%A3%E8%AA%AC/add_attachment" accept-charset="UTF-8" method="post"><input name="utf8" type="hidden" value="&#x2713;" /><input type="hidden" name="authenticity_token" value="rD9VrNMYSvqIWFufAP/jY+J89UJ7ihdOHqt4QqKrwoE7T01LJMfFKFdsrNd3JP+e+lvB0qIbAQ6OFnPFgGEf9g==" />
  <div class="box">
  <p><span id="attachments_fields">
</span>
<span class="add_attachment">
<input type="file" name="attachments[dummy][file]" class="file_selector" multiple="multiple" onchange="addInputFiles(this);" data-max-file-size="209715200" data-max-file-size-message="このファイルはアップロードできません。添付ファイルサイズの上限(200 MB)を超えています。" data-max-concurrent-uploads="2" data-upload-path="/uploads.js" data-description-placeholder="説明 (任意)" />
(サイズの上限: 200 MB)
</span>

</p>
  </div>
<input type="submit" name="commit" value="追加" />
<a onclick="$(&#39;#add_attachment_form&#39;).hide(); return false;" href="/projects/vivid-rtos/wiki/K210_rt-thread_%E3%83%93%E3%83%AB%E3%83%89%E8%A7%A3%E8%AA%AC">キャンセル</a>
</form></div>

<p class="other-formats">他の形式にエクスポート:  <span><a class="pdf" rel="nofollow" href="/projects/vivid-rtos/wiki/K210_rt-thread_%E3%83%93%E3%83%AB%E3%83%89%E8%A7%A3%E8%AA%AC.pdf">PDF</a></span>
  <span><a class="html" rel="nofollow" href="/projects/vivid-rtos/wiki/K210_rt-thread_%E3%83%93%E3%83%AB%E3%83%89%E8%A7%A3%E8%AA%AC.html">HTML</a></span>
  <span><a class="txt" rel="nofollow" href="/projects/vivid-rtos/wiki/K210_rt-thread_%E3%83%93%E3%83%AB%E3%83%89%E8%A7%A3%E8%AA%AC.txt">TXT</a></span>
</p>


        
        <div style="clear:both;"></div>
    </div>
</div>
</div>

<div id="ajax-indicator" style="display:none;"><span>ロード中...</span></div>
<div id="ajax-modal" style="display:none;"></div>

<div id="footer">
  <div class="bgl"><div class="bgr">
    Powered by <a href="https://www.redmine.org/">Redmine</a> &copy; 2006-2018 Jean-Philippe Lang
  </div></div>
</div>
</div>
</div>

</body>
</html>

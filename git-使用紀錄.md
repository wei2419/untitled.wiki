Git 使用
先下載git bash
在要儲存的資料夾中點選右鍵
選擇git bash here
新建立的話用git init
要抓線上資料的話git clone + git網址
指令:
* 	Git add . (新增全部修改) 
        如果要指定文件 就把.改成文件名稱

*	Git commit -m “備註”
        不加-m 好像會要打開編輯器 沒有用過

* 	Git status (查看現在文件狀態 看那些修改過或是已經添加還沒有push的)

* 	Git remote add + 名稱 + git網址(把這個git網址新增成一個名字)
        不加add就是查看有哪些remote

* 	Git push + remote(選一個) +master(分支) (把修改好的push到github上面)
        Push 跟 remote 中間加上-u 的話就可以把這次設定成預設值

* 	Git log (看紀錄)

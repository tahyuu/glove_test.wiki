Welcome to the glove_test wiki!
QMessageBox
```
from PyQt4.QtGui import *  
from PyQt4.QtCore import *  
    def msg1(self):
        #使用infomation信息框
        QMessageBox.information(self,"标题","消息正文",QMessageBox.Yes|QMessageBox.No,QMessageBox.Yes)
    def msg2(self):
         QMessageBox.question(self,"标题","问答消息正文",QMessageBox.Yes|QMessageBox.No,QMessageBox.Yes)
    def msg3(self):
        QMessageBox.warning(self,"标题","警告消息正文",QMessageBox.Yes|QMessageBox.No,QMessageBox.Yes)
    def msg4(self):
        QMessageBox.critical(self,"标题","严重错误消息正文",QMessageBox.Yes|QMessageBox.No,QMessageBox.Yes)
    def msg5(self):
        QMessageBox.about(self,"标题","关于消息正文")
```

#### 界面背后会显示一个白框

```
1, in eric, need to Gerate Diag Code.
2, change "class Test_W(QDialog, Ui_Test_W):" from QDialog to QWidget
```
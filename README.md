# 供应链凭据披露语言的关联约束与签发

fixtures/program.txt 是一份源码样例，fixtures/inputs.json 是对应的合成业务输入。manifest.json 记录交接时的原始字节指纹。

## 对接约定

field 定义输入披露等级。recipient 的用途能力对应签发人、接收群及授权期；未登记允许直接使用的字段只可作受约束的内部计算。by 形成输出分组，where 为适用条件，choose 的分支会改变输出值。台账中的日期是演练的连续日序。单个分组的披露依据含实际参与的供货方集合，issued 为已正式交付的数据，requests 为独立新增签发申请。

## 检查输入

使用 Python 3.11 或更新版本，仅需标准库。运行 `python3 -m unittest -v` 核验实际目录及资料。运行 `python3 fixture_tool.py inspect` 查看源文件行数和输入项，`python3 fixture_tool.py show` 可原样显示源码。--fixtures 参数接受另一份同结构的交接目录。数字、字符、缩进及换行均保留为交接时记录的内容。

# Static_cast<br>
usage: **static_cast**<type-id>(expression)<br>
explanation: do not promise security!<br>
situation: 1. void pointer -> other types of pointers<br>
           2. change usual stanford conversion<br>
           3. avoid possible misunderstandings of multiple conversions<br>

***


#Dynamic_cast<br>
usage: **dynamic_cast**<type-id>(expression)<br>
explanation:该运算符把expression转换成type-id类型的对象。Type-id必须是类的指针、类的引用或者void *；如果type-id是类指针类型，那么expression也必须是一个指针，如果type-id是一个引用，那么expression也必须是一个引用。<br>

***
#reinpreter_cast<br>
#const_cast<br>
[The resource of this usage](http://www.cnblogs.com/chio/archive/2007/07/18/822389.html)
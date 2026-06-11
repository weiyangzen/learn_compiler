# Research: sources/binutils-gdb/gprofng/src/ClassFile.h

Source group: `group-000464-3365febaddf6`
Grouped report: `Docs/researches/groups/group-000464-3365febaddf6_research.md`

## `sources/binutils-gdb/gprofng/src/ClassFile.h`
- Purpose: declares `ClassFile` as a `Module` subclass specialized for Java class files.
- Important symbols: overrides `readFile()` and `get_disasm()`, exposes static `get_java_file_name()`, and keeps parser state in `cf_buf`, `input`, `bcpool`, `cur_jmthd`, name fields, and `byteCodeInfo`.
- Dependencies: inherits from `Module`; forward-declares `DataInputStream`, `BinaryConstantPool`, `JMethod`, `StringBuilder`, `ByteCodeInfo`.
- Integration role: this is the ABI boundary other `gprofng` code uses for Java module loading/disassembly without needing constant-pool details.
- Risks: raw-pointer ownership everywhere, no copy/move controls shown, and helper methods imply this type is stateful and single-use per loaded file.
- Study notes: the private API mirrors the parser phases in the `.cc`: file open, opcode naming, attribute scan, constant rendering, instruction rendering.

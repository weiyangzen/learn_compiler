# Research: sources/binutils-gdb/gprofng/src/ClassFile.cc

Source group: `group-000464-3365febaddf6`
Grouped report: `Docs/researches/groups/group-000464-3365febaddf6_research.md`

## `sources/binutils-gdb/gprofng/src/ClassFile.cc`
- Purpose: implements Java `.class` parsing for `gprofng`, including constant-pool decoding, attribute scanning, Java method discovery, line-number mapping, and bytecode disassembly.
- Important symbols: `DataInputStream` is the local big-endian bounded reader; `BinaryConstantPool` parses/lazily resolves constant-pool strings; `ClassFile::readFile()` builds `JMethod` objects and source mappings; `printCodeSequence()` formats JVM bytecodes; `get_java_file_name()` converts class names to source/class paths.
- Dependencies: tightly coupled to `Module`, `DbeSession`, `JMethod`, `DbeFile`, `StringBuilder`, and the repo’s allocation/error helpers (`xmalloc`, `dbe_strdup`, `append_msg`, `Dprintf`).
- Integration role: turns raw class files into `Module`/`Function` metadata so higher layers can show Java source, map bytecode PCs to lines, and disassemble method bodies.
- Risks: manual parser with raw offsets/pointers; many helpers use static buffers (`access_flags_to_str`, type/offset formatters), so output is not thread-safe; `convertName()` mutates cached constant-pool strings in place; `printCodeSequence()` appears to mishandle `multianewarray` by not consuming the dimensions byte, which can desynchronize later decoding.
- Study notes: `readAttributes()` is the core semantic pass; `Code` stores bytecode location/size into `JMethod`, `LineNumberTable` accumulates `ByteCodeInfo`, and the post-pass at the end of `readFile()` pushes line mappings into `JMethod::add_PC_info()`.

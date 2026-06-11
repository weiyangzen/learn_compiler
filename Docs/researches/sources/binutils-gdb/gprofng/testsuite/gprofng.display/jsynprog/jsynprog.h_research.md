# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/jsynprog.h

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/jsynprog.h`
- Purpose: JNI header declaring the native ABI expected by `jsynprog.java`.
- Important symbols/config: exported JNI signatures for timer, compute, and cross-language call methods.
- Dependencies: `jni.h`.
- Integration role: C/C++ compilation contract for `cloop.cc`.
- Risks: comments show some signatures inconsistently (`JavaCJava` and `isJVMPI` comments mention extra parameters/`(I)V`-style text), so this file should be treated as generated API surface, not authoritative documentation.
- Study notes: if Java native method signatures change, this header and `cloop.cc` must be regenerated/updated together.

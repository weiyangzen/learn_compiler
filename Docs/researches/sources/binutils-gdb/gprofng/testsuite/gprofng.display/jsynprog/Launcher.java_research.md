# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Launcher.java

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Launcher.java`
- Purpose: synthetic dynamic-class loader for exercising profiling of runtime-defined Java bytecode.
- Important symbols/config: embedded classfile bytes `bClassGenerated`, singleton `DynClassLoader`, reflective invocation of dynamically defined class `main`.
- Dependencies: Java reflection, custom inner `ClassLoader`.
- Integration role: drives a dynamic-loading scenario so gprofng can observe/generated methods not present as `.class` files on disk.
- Risks: raw embedded bytecode must stay consistent with the expected class name/signatures; exception handling only reports coarse failure categories.
- Study notes: only invokes the generated method named `main`; `getPersistentInstance()` keeps one loader alive, which can affect class identity/redefinition behavior.

# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-eval.cc

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-eval.cc`
Purpose: evaluate x86-64 ABI handling of method calls returning different aggregate shapes. Important symbols: `SimpleBase`, `SimpleDerived`, `NonTrivialDestructorDerived`, packed `UnalignedFields`, `UnalignedFieldsInBase`, `Bitfields`, and class `Foo` whose methods assert a private `tag` and return these types. Dependencies: C++ runtime headers plus ABI behavior for aggregate return classification. Integration role: lets GDB call methods and materialize return values correctly at `return 0;  // break-here` in `main`. Risks/study notes: comments explicitly encode ABI expectations about register versus stack returns.

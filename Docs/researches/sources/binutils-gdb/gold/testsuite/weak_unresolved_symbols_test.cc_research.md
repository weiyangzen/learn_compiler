# Research: sources/binutils-gdb/gold/testsuite/weak_unresolved_symbols_test.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_unresolved_symbols_test.cc`
- Purpose: source fixture for `--weak-unresolved-symbols`, where unresolved `foo` still needs GOT/dynsym handling under `-fPIE`.
- Symbols/config: unresolved `foo()`, fallback `bar()`, function pointer `p=&bar`, `main()` compares `p` to `&foo`. Integration: demonstrates why special linker option is needed to tolerate unresolved weak-like cases. Risk/study: comparison to unresolved function address is the key relocation trigger.

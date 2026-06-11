# Research: sources/binutils-gdb/config/sjlj.m4

Source group: `group-000167-d49da3a65c18`
Grouped report: `Docs/researches/groups/group-000167-d49da3a65c18_research.md`

## `sources/binutils-gdb/config/sjlj.m4`
Defines `GCC_CHECK_SJLJ_EXCEPTIONS`, a compile-only probe for whether the compiler is configured to use setjmp/longjmp exceptions. The test intentionally fails compilation if `__USING_SJLJ_EXCEPTIONS__` is defined, then caches the result in `ac_cv_sjlj_exceptions`. Its role is to expose exception-model configuration to later configure logic without needing runtime tests. The macro is small and robust, but it relies entirely on a compiler-specific preprocessor symbol, so correctness is only as good as that contract.

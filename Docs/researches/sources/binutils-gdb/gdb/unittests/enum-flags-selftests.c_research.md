# Research: sources/binutils-gdb/gdb/unittests/enum-flags-selftests.c

Source group: `group-000397-fe418bd402a1`
Grouped report: `Docs/researches/groups/group-000397-fe418bd402a1_research.md`

## `sources/binutils-gdb/gdb/unittests/enum-flags-selftests.c`
Comprehensive compile-time and runtime tests for the `DEF_ENUM_FLAGS_TYPE` facility and generated operator semantics. It uses `CHECK_VALID_EXPR`-style compile checks to prove type-safety across raw enums, flags enums, ints, comparisons, deleted operators, ternary expressions, and then runtime checks for stringification and basic operations; integration is important because `enum_flags` is used widely for strongly-typed bitmasks, and these tests document the intended “stronger than raw enum” API boundaries.

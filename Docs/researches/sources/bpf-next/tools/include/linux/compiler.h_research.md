# Research: sources/bpf-next/tools/include/linux/compiler.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/compiler.h`
Purpose: core compiler abstraction layer for tools, including compile-time assertions, barriers, type helpers, and single-copy access primitives. Important symbols: `compiletime_assert`, `barrier`, `__same_type`, `const_true`, `READ_ONCE`, `WRITE_ONCE`, `OPTIMIZER_HIDE_VAR`, and `__BUILD_BUG_ON_ZERO_MSG`; `__read_once_size`/`__write_once_size` use `__may_alias__` typedefs to avoid strict-aliasing failures. Dependencies/integration: includes `compiler_types.h` and `linux/types.h`; many higher-level tool headers rely on its attributes and access semantics. Risk/study note: `READ_ONCE`/`WRITE_ONCE` only model compiler ordering, not full concurrency semantics, and large objects fall back to `memcpy`.

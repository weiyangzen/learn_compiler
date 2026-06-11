# Research: sources/bpf-next/arch/x86/boot/bitops.h

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/bitops.h`
- Purpose: tiny boot-only bit operations implementation, avoiding the full kernel bitops header.
- Important symbols/configuration: `constant_test_bit()`, `variable_test_bit()`, `test_bit()`, `set_bit()`; `_LINUX_BITOPS_H` is pre-defined to block normal kernel bitops inclusion.
- Dependencies/integration: uses `linux/types.h` and `asm/asm.h`; assembly uses `btl`/`btsl`.
- Integration role: shared utility for early boot code where only minimal inline bit operations are needed.
- Risks: 32-bit word assumptions are explicit (`u32 *`, `nr >> 5`); no memory barriers or atomic semantics beyond raw instruction behavior.
- Study notes: `test_bit()` uses `__builtin_constant_p()` to select a constant-foldable pure-C path versus inline asm.

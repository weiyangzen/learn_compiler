# Research: sources/bpf-next/arch/mips/lib/memset.S

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/memset.S`
Purpose: optimized assembly for `memset` and zeroing helpers with EVA-aware exception handling.

Important symbols/configuration: macro `__BUILD_BZERO`; exported `memset` and `__bzero`; alignment handling via partial left/right stores or byte fallback; large-block fill via repeated `f_fill64`; exception fixups compute remaining bytes for user-facing zeroing helpers.

Dependencies/integration: depends on word size, micromips quirks, EVA support, and exception-table plumbing.

Risks: fixup math is subtle; code shape changes under `CONFIG_CPU_NO_LOAD_STORE_LR` and `CONFIG_CPU_MICROMIPS`.

Study notes: unlike generic memset, this assembly also serves fault-tolerant zeroing semantics.

# Research: sources/bpf-next/arch/mips/lib/memcpy.S

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/memcpy.S`
Purpose: optimized assembly for `memcpy`, `memmove`, reverse copy, and raw user-copy backends, including EVA support and exception recovery.

Important symbols/configuration: macro generator `__BUILD_COPY_USER`; exported `memcpy`, `memmove`, `__rmemcpy`, `__raw_copy_from_user`, `__raw_copy_to_user`; alignment-specific fast paths, optional prefetching, LR-based unaligned handling, and extensive exception-table fixups.

Dependencies/integration: depends on CPU width, endianness, EVA, prefetch capability, and uaccess thread bookkeeping (`THREAD_BUADDR`) for precise fault recovery.

Risks: one of the most fragile files in the subset; user-copy semantics depend on exact maintenance of `src`, `dst`, and `AT`; many build-time CPU options materially change code shape.

Study notes: read comments around “Spec” and exception handler invariants first; they explain the whole design.

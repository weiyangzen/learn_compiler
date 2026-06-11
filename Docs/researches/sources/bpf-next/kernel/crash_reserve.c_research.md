# Research: sources/bpf-next/kernel/crash_reserve.c

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/crash_reserve.c`
Purpose: parse `crashkernel=` command lines and reserve crash kernel memory, optional low memory, and optional CMA-backed crash memory.

Important symbols/configuration:
- Parsers: `parse_crashkernel_mem()`, `parse_crashkernel_simple()`, `parse_crashkernel_suffix()`, `parse_crashkernel()`.
- Resources: global `crashk_res` and `crashk_low_res`.
- Reservation helpers: `reserve_crashkernel_generic()`, `reserve_crashkernel_low()`, `reserve_crashkernel_cma()`.

Dependencies/integration:
- Uses `memparse`, `memblock_phys_alloc_range`, `kmemleak_ignore_phys`, CMA APIs, I/O resource insertion, and arch-defined crash address limits.
- `CONFIG_ARCH_HAS_GENERIC_CRASHKERNEL_RESERVATION` enables generic reservation flow and `,high/,low/,cma` suffix parsing.

Risks:
- Parser behavior depends on “last matching crashkernel=” occurrence and suffix filtering.
- Reservation retry/fallback logic between low/high memory is subtle and architecture-dependent.
- The code intentionally rounds total RAM for parsing heuristics; that can affect which range selector matches.

Study notes:
- The split between parsing and actual reservation is clean; read `parse_crashkernel()` then `reserve_crashkernel_generic()`.
- `get_last_crashkernel()` explains how multiple command-line instances interact.

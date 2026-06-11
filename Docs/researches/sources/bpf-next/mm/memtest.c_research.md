# Research: sources/bpf-next/mm/memtest.c

Source group: `group-004009-d72019666813`
Grouped report: `Docs/researches/groups/group-004009-d72019666813_research.md`

## `sources/bpf-next/mm/memtest.c`
- Purpose: early-boot physical memory tester that writes/verifies fixed data patterns over free memblock ranges, reserves detected bad regions, and reports total bad memory through procfs-style meminfo output.
- Important symbols/configuration: `patterns[]` is the fixed test corpus; `memtest=` early boot parameter controls pass count or defaults to all patterns; `early_memtest()` drives passes over `[start,end)`; `reserve_bad_mem()` records failures with `memblock_reserve()`; `memtest_report_meminfo()` exposes `EarlyMemtestBad`.
- Dependencies: built around `memblock` free-range iteration (`for_each_free_mem_range`), direct kernel virtual mapping via `__va()`, boot-time logging, and optional procfs reporting.
- Integration role: runs before normal runtime memory management is fully active, marking defective physical ranges unavailable so later allocators and subsystems do not use them.
- Risks: only tests free memblock ranges visible at this stage, uses destructive write/read patterns, and assumes the tested physical memory is directly addressable through `__va()`; alignment handling is manual (`ALIGN(start_phys, sizeof(pattern))`), so edge bytes outside aligned coverage are intentionally skipped.
- Study notes: `memtest()` itself is compact and shows the exact detection/reservation strategy; pass ordering in `early_memtest()` walks the requested count backward and wraps via modulo into `patterns[]`, so repeated requests cycle the fixed pattern table rather than expanding it.

# Research: sources/bpf-next/tools/perf/util/map.c

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/map.c`
- Purpose: implementation of individual memory map objects that bridge runtime virtual addresses to DSOs and symbols.
- Important symbols/config:
  - Constructors: `map__new()` for user/process mappings, `map__new2()` for kernel/module/vmlinux-style maps with deferred bounds.
  - Address conversions: `map__dso_map_ip()`, `map__rip_2objdump()`, `map__objdump_2mem()`, `map__objdump_2rip()`.
  - Classification helpers: `__map__is_kernel()`, `__map__is_extra_kernel_map()`, `__map__is_bpf_prog()`, `__map__is_bpf_image()`, `__map__is_ool()`.
  - Symbol loading/lookup: `map__load()`, `map__find_symbol*()`, `map__fixup_start/end()`.
- Dependencies: DSO and machine lookup, namespace info, thread namespace context, VDSO helpers, symbol/srcline layers.
- Integration role: every symbol lookup goes through maps to convert memory addresses into DSO-relative coordinates and to lazily load symbol tables.
- Risks:
  - Environment-rewriting logic for Android libs, anonymous executable mappings, and VDSO is subtle and path-dependent.
  - `map__load()` logs and returns degraded states rather than propagating fatal errors.
  - Kernel entry trampoline special-casing in `map__rip_2objdump()` can surprise readers expecting purely local map arithmetic.
- Study notes: understand the distinction between mapping types `DSO` vs `IDENTITY`; many later calculations depend on that choice.

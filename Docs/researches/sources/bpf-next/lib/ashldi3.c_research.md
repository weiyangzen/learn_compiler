# Research: sources/bpf-next/lib/ashldi3.c

Source group: `group-003956-8f5e4fa4ebed`
Grouped report: `Docs/researches/groups/group-003956-8f5e4fa4ebed_research.md`

## `sources/bpf-next/lib/ashldi3.c`
- Purpose: libgcc-style helper implementing 64-bit arithmetic left shift on targets that need kernel-provided compiler runtime support.
- Important symbols: `__ashldi3(long long u, word_type b)` using `DWunion` from `linux/libgcc.h` to manipulate the high/low 32-bit halves.
- Integration role: built only under `CONFIG_GENERIC_LIB_ASHLDI3` and exported for linkage satisfaction from generated code or architecture support paths.
- Study note: logic splits on whether the shift crosses the 32-bit boundary (`bm = 32 - b`), with explicit carry propagation from low to high word. This is ABI/runtime support code, not a normal subsystem API.

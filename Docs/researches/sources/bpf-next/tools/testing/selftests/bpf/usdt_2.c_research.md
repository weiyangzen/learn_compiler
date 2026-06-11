# Research: sources/bpf-next/tools/testing/selftests/bpf/usdt_2.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/usdt_2.c`
- Purpose: x86_64-only counterpart using the default two-instruction nop/nop5 sequence from `usdt.h`.
- Important symbols/config: `usdt_2()` is 16-byte aligned and emits `USDT(optimized_attach, usdt_2)`.
- Dependencies/integration: paired with `usdt_1.c` to compare attach behavior across different probe-site NOP encodings.
- Risks/study notes: useful for studying how optimized attach logic handles different nop footprints.

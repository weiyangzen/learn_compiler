# Research: sources/bpf-next/tools/testing/selftests/bpf/usdt_1.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/usdt_1.c`
- Purpose: x86_64-only test TU defining a USDT site with a forced single-byte NOP encoding.
- Important symbols/config: overrides `USDT_NOP` before including `usdt.h`; `usdt_1()` is 16-byte aligned and emits `USDT(optimized_attach, usdt_1)`.
- Dependencies/integration: relies on `usdt.h`; likely paired with attach-optimization tests that care about exact NOP size/layout.
- Risks/study notes: only builds on `__x86_64__`; probe-site encoding is the whole point.

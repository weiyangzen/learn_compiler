# Research: sources/bpf-next/arch/loongarch/include/asm/timex.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/timex.h`
- Purpose/keys: cycle counter helpers `get_cycles()`, `get_cycles_hi()`, and `get_cycles64()` based on `rdtime_*`.
- Deps/role: used by scheduler timing, profiling, VDSO, and clocksource code.
- Risks/notes: 32-bit `get_cycles64()` uses a retry loop to avoid torn reads; any change must preserve monotonicity.

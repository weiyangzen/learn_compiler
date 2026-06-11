# Research: sources/bpf-next/tools/perf/arch/arm/util/auxtrace.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm/util/auxtrace.c`
- Purpose: ARM-side AUX trace recorder selection and 32-bit AUX mmap head/tail access helpers.
- Important symbols: PMU discovery helpers for ETM/SPE/HiSilicon PTT, `auxtrace_record__init()`, `compat_auxtrace_mmap__read_head()`, `compat_auxtrace_mmap__write_tail()`.
- Dependencies: perf PMU/evlist infra, sysfs, ARM asm for `ldrd/strd`, per-feature record init functions.
- Integration role: chooses exactly one active AUX trace backend and exposes compat mmap access for 32-bit ARM.
- Risks/study notes: concurrent AUX trace backends are explicitly rejected; PMU discovery for SPE/PTT is sysfs/name based and can partially fail.

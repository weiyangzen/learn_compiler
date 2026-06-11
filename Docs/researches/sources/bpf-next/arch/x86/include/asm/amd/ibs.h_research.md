# Research: sources/bpf-next/arch/x86/include/asm/amd/ibs.h

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/include/asm/amd/ibs.h`
- Purpose: AMD IBS register/bitfield definitions and sample-buffer layout for perf/IBS tooling.
- Important symbols/config: data-source constants; unions `ibs_fetch_ctl`, `ibs_op_ctl`, `ibs_op_data`, `ibs_op_data2`, `ibs_op_data3`, `ic_ibs_extd_ctl`; `struct perf_ibs_data`.
- Dependencies/integration: depends on MSR index definitions and is designed for low-level perf/IBS code consuming raw MSR layouts.
- Risks/study notes: bitfields mirror hardware documentation closely; any mismatch becomes an ABI/decoding bug. The comments cite Fam19h documentation as the source of truth.

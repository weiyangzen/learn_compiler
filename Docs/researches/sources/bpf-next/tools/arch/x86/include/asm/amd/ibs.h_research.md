# Research: sources/bpf-next/tools/arch/x86/include/asm/amd/ibs.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/x86/include/asm/amd/ibs.h`
- Purpose: x86 AMD IBS data-layout header describing MSR-backed fetch/op sample formats and perf transport structure.
- Important symbols and deps: data-source constants, unions `ibs_fetch_ctl`, `ibs_op_ctl`, `ibs_op_data{,2,3}`, `ic_ibs_extd_ctl`, and `struct perf_ibs_data`. It depends on `msr-index.h`.
- Integration/risk/study notes: these are packed bitfield views of hardware MSRs, so exact field widths/order matter. Good study target if tracing how perf decodes IBS raw sample payloads.

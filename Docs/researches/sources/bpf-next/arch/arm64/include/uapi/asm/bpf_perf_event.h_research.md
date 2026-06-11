# Research: sources/bpf-next/arch/arm64/include/uapi/asm/bpf_perf_event.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/bpf_perf_event.h`
Purpose: arm64 perf/BPF register type aliasing.

Important symbols/configuration: `typedef struct user_pt_regs bpf_user_pt_regs_t`.

Dependencies/integration: BPF perf event helpers consume ptrace register layout without duplicating it.

Risks/study notes: UAPI layout coupling means `user_pt_regs` compatibility matters to BPF tooling too.

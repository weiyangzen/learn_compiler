# Research: sources/bpf-next/arch/powerpc/include/asm/bpf_perf_event.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/bpf_perf_event.h`
Purpose: minimal bridge for BPF perf-event register typing on powerpc. It aliases the user register frame type BPF helpers should expect.
Key symbols/config: `typedef struct user_pt_regs bpf_user_pt_regs_t;`, dependency `asm/ptrace.h`.
Integration/risk/study: Very small but ABI-relevant for tracing/BPF programs that read pt_regs.

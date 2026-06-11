# Research: sources/bpf-next/arch/um/include/asm/bpf_perf_event.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/bpf_perf_event.h`
- Purpose: exposes generic BPF perf-event UAPI for UML, since UML lacks its own uapi wrapper generation path.
- Important symbols: include of `asm-generic/bpf_perf_event.h`.
- Dependencies/integration: header-only compatibility shim.
- Risks/study notes: no UML-specific behavior.

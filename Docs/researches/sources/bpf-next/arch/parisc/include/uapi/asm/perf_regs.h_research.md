# Research: sources/bpf-next/arch/parisc/include/uapi/asm/perf_regs.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/perf_regs.h`
Purpose: enumerates user-visible PA-RISC register IDs for perf sampling.

Important symbols/configuration:
- `enum perf_event_parisc_regs` covers GRs, SRs, IAOQ/IASQ, and selected control registers.
- `PERF_REG_PARISC_MAX` terminator.

Dependencies/integration:
- Used by perf register sampling and userspace perf tooling.

Risks/study notes:
- Register ordering is ABI-visible to perf userspace.

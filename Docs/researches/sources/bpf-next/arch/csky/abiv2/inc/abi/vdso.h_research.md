# Research: sources/bpf-next/arch/csky/abiv2/inc/abi/vdso.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/inc/abi/vdso.h`
- Purpose: embeds ABI v2 syscall-ID setup instruction for VDSO.
- Key symbols: `SET_SYSCALL_ID` raw opcode for `movi r7, 173`.
- Dependencies/integration: syscall register is `r7` in v2.
- Risks: magic immediate/opcode must stay aligned with VDSO entry expectations.
- Study notes: compact ABI marker.

# Research: sources/bpf-next/arch/hexagon/include/uapi/asm/registers.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/uapi/asm/registers.h`
Purpose: userspace-visible trap-frame and event-record layout. Key items: `struct hvm_event_record`, large `struct pt_regs` with packed paired-register unions, and access macros for ELR, cause, mode bits, PSP, BADVA, and single-step flags. Dependencies/integration: central ABI shared by entry assembly, signal/ptrace/kgdb, and core dumps. Risks/study: comments explicitly warn that register ordering must not change because `ptrace.c` and signal restoration depend on exact memory layout.

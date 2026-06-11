# Research: sources/bpf-next/arch/riscv/include/asm/sbi.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/sbi.h`
Large interface header for the RISC-V Supervisor Binary Interface. It enumerates SBI extensions/FIDs, PMU/event formats, NaCl/FWFT/MPXY/debug-trigger shared-memory layouts, return codes, and declares all public SBI call wrappers plus version/error helpers and static-key RFENCE selection. Integration role is the firmware boundary for timers, IPIs, remote fences, suspend/reset, PMU, debug console, and KVM-facing features. Risk/study points: many enums double as stable firmware ABI, and the header supports both legacy SBI v0.1 and newer extension-based SBI.

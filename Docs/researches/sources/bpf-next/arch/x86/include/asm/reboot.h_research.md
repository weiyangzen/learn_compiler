# Research: sources/bpf-next/arch/x86/include/asm/reboot.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/reboot.h`
- Defines x86 reboot/shutdown abstraction `machine_ops`, restart constants `MRR_BIOS`/`MRR_APM`, and crash/NMI shootdown interfaces.
- Integration spans generic reboot, real-mode reboot assembly, and crash paths. Risk: comments note exact dispatch matching with `reboot.S`; callback signatures and emergency/crash flows are sensitive to execution context.

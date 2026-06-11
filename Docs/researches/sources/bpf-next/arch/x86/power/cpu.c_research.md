# Research: sources/bpf-next/arch/x86/power/cpu.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/power/cpu.c`
Core suspend/hibernate CPU-context save/restore path, including descriptor tables, control registers, FPU state boundaries, model-specific MSR save/restore, BSP-online checks, and platform-specific MSR quirk registration. Important symbols are `saved_context`, `save_processor_state()/restore_processor_state()`, `msr_build_context()`, and the DMI/CPUID tables for extra MSR preservation. Risks are ordering-sensitive restore logic (`GS_BASE`, FRED, TR/LDT, microcode, saved MSRs) and quirk accumulation across callbacks.

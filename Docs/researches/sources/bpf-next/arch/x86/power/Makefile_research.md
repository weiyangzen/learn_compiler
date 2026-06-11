# Research: sources/bpf-next/arch/x86/power/Makefile

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/power/Makefile`
Power-management build rules: disable stack protector for `cpu.o`, strip LTO for restore-safety, and select suspend/hibernation objects by config and bitness. Integration note: comments document toolchain constraints around resume code generation, which are ABI-relevant.

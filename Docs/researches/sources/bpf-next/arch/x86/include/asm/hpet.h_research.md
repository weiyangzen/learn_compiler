# Research: sources/bpf-next/arch/x86/include/asm/hpet.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/hpet.h`
Declares HPET register offsets/bitfields, global state, and optional RTC-emulation interfaces. It is the architectural contract for HPET timer/MMIO use and MSI/RTC emulation; risks are config-dependent stubs and the requirement that callers respect period/counter-size constraints from the hardware spec.

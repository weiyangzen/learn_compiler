# Research: sources/bpf-next/include/dt-bindings/clock/alphascale,asm9260.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/alphascale,asm9260.h`
ASM9260 clock ID definitions for AHB-gated peripherals and divider outputs. It serves as the DTS/provider-consumer ABI; visible risk: `CLKID_SYS_UART4` is assigned `56`, the same value already used by `CLKID_SYS_UART3`, so consumers would alias unless that duplication is intentional.

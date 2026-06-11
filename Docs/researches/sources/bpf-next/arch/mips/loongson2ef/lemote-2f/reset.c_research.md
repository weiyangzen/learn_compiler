# Research: sources/bpf-next/arch/mips/loongson2ef/lemote-2f/reset.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/reset.c`
Purpose: board-family-specific reboot and shutdown sequencing. It includes chip-speed reset prep, CS5536 south-bridge reset for boxes, EC-triggered reset/shutdown for laptops, and GPIO-based shutdown for YeeLoong, selected by `mips_machtype`. Integration role is the concrete implementation behind common reset hooks; risk is large dependence on magic I/O ports, MSRs, and per-model behavior.

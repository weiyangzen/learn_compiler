# Research: sources/bpf-next/include/linux/irqchip/riscv-aplic.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/riscv-aplic.h`
Purpose: register and bitfield definition header for the RISC-V APLIC interrupt controller. Important symbols: domain/source/MSI/IDC register offsets, source mode encodings, target field masks, max sizes, and convenience macros for xMSI configuration depending on `CONFIG_RISCV_M_MODE`. Dependencies: bitops and build-time privilege-mode config. Risks/study notes: this is another hardware-contract header; endianness/MSI address-encoding macros are dense and are likely the main study target for bring-up or debugging.

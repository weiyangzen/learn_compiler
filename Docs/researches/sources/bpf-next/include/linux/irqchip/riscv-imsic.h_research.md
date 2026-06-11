# Research: sources/bpf-next/include/linux/irqchip/riscv-imsic.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/riscv-imsic.h`
Purpose: shared types and constants for the RISC-V IMSIC MSI interrupt file controller. Important symbols: MMIO page layout macros, CSR-style register indices, `struct imsic_local_config`, `struct imsic_global_config`, `imsic_get_global_config()`, and ACPI probe helpers under `CONFIG_ACPI && CONFIG_RISCV_IMSIC`. Dependencies: device/fwnode, bitops, per-CPU storage, and config gating. Risks/study notes: the global-config comment documents the MSI target-address scheme, which is the critical conceptual piece; most runtime behavior is hidden in implementation.

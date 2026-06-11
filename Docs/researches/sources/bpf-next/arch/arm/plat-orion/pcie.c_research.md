# Research: sources/bpf-next/arch/arm/plat-orion/pcie.c

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/plat-orion/pcie.c`
Purpose: low-level Orion PCIe controller support covering link state, reset, decode-window programming, and config-space access.

Important symbols/configuration: register offsets/macros for BARs, decode windows, config address/data, mask/control/status, and soft reset. Key routines are `orion_pcie_reset`, `orion_pcie_setup_wins`, `orion_pcie_setup`, and config read/write helpers.

Dependencies: PCI core types/macros, MBUS DRAM topology via `mv_mbus_dram_info()`, `plat/addr-map.h`, and MMIO/delay helpers.

Integration role: programs the controller so PCIe BAR1 spans system DRAM, enables bus-master/memory/io decoding, enables interrupt lines A-D, and services config cycles for host bridge code.

Risks: `orion_pcie_setup_wins()` assumes DDR chip-select count fits available window slots and rounds aggregate DRAM size up to a power of two for BAR1, which may expose unused address space. Config accessors always return `PCIBIOS_SUCCESSFUL` except bad write size, so hardware access faults must be handled elsewhere.

Study notes: compare `rd_conf`, `rd_conf_tlp`, and `rd_conf_wa`; they encode different workarounds for devices behind the local bus or problematic config transactions.

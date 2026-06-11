# Research: sources/bpf-next/drivers/misc/mei/hw-me-regs.h

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/hw-me-regs.h`
Purpose: register and PCI ID definition header for classic ME/PCH/GSC-style MEI hardware.

Important symbols/configuration:
- Large list of Intel PCI device IDs from early ICH through newer platforms.
- PCI config offsets `PCI_CFG_HFS_1`..`PCI_CFG_HFS_6` and bit masks for D0i3, firmware SKU, PXP boot type, etc.
- MMIO register offsets: `H_CSR`, `ME_CSR_HA`, `H_D0I3C`, `H_HPG_CSR`, buffer window registers.
- Bit definitions for host/ME ready/reset/interrupt and D0i3/PGI control.

Dependencies:
- Used by `hw-me.c` for MMIO and PCI-config access logic.

Integration role:
- Hardware ABI contract for the ME transport implementation.

Risks:
- Bitfield misuse here would break reset, interrupt, or low-power sequencing across platforms.
- Device ID list is static and platform-specific; missing IDs would prevent binding.

Study notes:
- The important split is PCI config FW status vs MMIO transport control.
- `H_CSR`/`ME_CSR_HA` define the core ring-buffer transport state.

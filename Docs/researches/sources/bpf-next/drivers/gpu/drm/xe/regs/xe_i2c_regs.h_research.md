# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_i2c_regs.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_i2c_regs.h`
- Purpose: MMIO definitions for Xe’s I2C bridge/config/memory windows in SoC space.
- Important symbols: `I2C_BRIDGE_OFFSET`, `I2C_CONFIG_SPACE_OFFSET`, remap registers, `I2C_BRIDGE_PCICFGCTL`, `I2C_CONFIG_CMD`, `I2C_CONFIG_PMCSR`.
- Dependencies: uses PCI config offsets from `<linux/pci_regs.h>` and base offsets from `xe_regs.h`.
- Integration role: gives driver code fixed offsets for bridging into I2C-related PCI/config spaces and ACPI interrupt enable control.
- Risks: address math is entirely base-offset driven; any `SOC_BASE` mismatch affects all derived definitions.
- Study notes: this is a thin map header, not protocol logic; interesting part is the split between bridge/config/mem-space windows.

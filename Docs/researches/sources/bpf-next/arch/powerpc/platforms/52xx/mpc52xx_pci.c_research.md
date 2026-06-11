# Research: sources/bpf-next/arch/powerpc/platforms/52xx/mpc52xx_pci.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/52xx/mpc52xx_pci.c`
Purpose: native PCI host-bridge implementation for MPC52xx, including config-space accesses, window programming, and resource fixups. Important symbols: register definitions/`struct mpc52xx_pci`, config ops `mpc52xx_pci_read_config`/`write_config`, bridge programming in `mpc52xx_pci_setup()`, resource sanitization `mpc52xx_pci_fixup_resources()`, and public entry points `mpc52xx_add_bridge()` / `mpc52xx_setup_pci()`. Dependencies include OF range parsing, `pci_process_bridge_OF_ranges`, PPC host bridge APIs, and optional legacy MPC5200 erratum workaround for type-1 config cycles. Integration role: board files call `mpc52xx_setup_pci()` or `mpc52xx_add_bridge()` to instantiate the native host bridge from DT. Risks/study notes: resource handling assumes Linux, not firmware, reassigns device BARs; window calculations are tightly coupled to bridge register encoding.

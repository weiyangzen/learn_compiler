# Research: sources/bpf-next/drivers/net/ethernet/8390/stnic.c

Source group: `group-002380-da7b47af8ae8`
Grouped report: `Docs/researches/groups/group-002380-da7b47af8ae8_research.md`

## `sources/bpf-next/drivers/net/ethernet/8390/stnic.c`
- Purpose: SH7750 SolutionEngine-specific NS DP83902A driver for the ST-NIC board, using custom memory-mapped halfword accessors instead of generic port I/O.
- Important symbols/config: hardcoded MAC fallback `stnic_eadr[]`, register aliases and MMIO helpers `STNIC_READ/WRITE()`, board hooks `stnic_reset()`, `stnic_get_hdr()`, `stnic_block_input()`, `stnic_block_output()`, `stnic_init()`.
- Dependencies: SH/SolutionEngine platform headers (`mach-se`, `machvec`, optional BIOS MAC fetch), 8390 core (`alloc_ei_netdev()`, `NS8390_init()`, `ei_interrupt`, `ei_netdev_ops`), direct physical-address MMIO macros like `PA_83902`.
- Integration role: module init probes only on `MACH_SE`, allocates one global `stnic_dev`, requests a fixed IRQ, wires 8390 callbacks, initializes the controller, and registers the netdev.
- Risks: single-device global design, hardcoded/fallback MAC, fixed IRQ/base assumptions, and architecture-specific raw MMIO accesses. Cleanup assumes probe succeeded and `stnic_dev` is valid.
- Study notes: this file shows the minimum 8390 integration surface on a non-PC bus: reset, header read, block input/output, and initial `ei_status` page layout.

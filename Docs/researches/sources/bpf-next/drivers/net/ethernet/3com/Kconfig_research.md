# Research: sources/bpf-next/drivers/net/ethernet/3com/Kconfig

Source group: `group-002378-1f63b9bfd4bc`
Grouped report: `Docs/researches/groups/group-002378-1f63b9bfd4bc_research.md`

## `sources/bpf-next/drivers/net/ethernet/3com/Kconfig`
- Purpose: Kconfig menu for 3Com Ethernet drivers.
- Important symbols: `NET_VENDOR_3COM` gates the submenu; `VORTEX` enables `3c59x.c` and depends on `(PCI || EISA) && HAS_IOPORT_MAP` while selecting `MII`; `TYPHOON` enables another driver and selects `CRC32`.
- Dependencies/integration: directly controls whether the `3c59x` object is built, and ties user-facing help text to the source/documentation path.
- Risks/study notes: the help text explicitly points to `Documentation/.../vortex.rst` and the source comments for operational caveats; no hidden selects beyond `MII` for `VORTEX`.

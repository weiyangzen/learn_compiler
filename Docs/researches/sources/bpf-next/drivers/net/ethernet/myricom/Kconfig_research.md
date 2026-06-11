# Research: sources/bpf-next/drivers/net/ethernet/myricom/Kconfig

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/myricom/Kconfig`
- Purpose: Adds the Myricom vendor menu and Myri-10G driver options.
- Important symbols/configuration: `MYRI10GE` tristate depends on `PCI && INET`, selects `FW_LOADER` and `CRC32`; optional `MYRI10GE_DCA` enables Direct Cache Access support when DCA is available.
- Dependencies: PCI/INET and optionally DCA.
- Integration role: Build-time control for the Myri-10G driver and its optional DCA path.
- Risks: DCA is constrained with `!(MYRI10GE=y && DCA=m)` to avoid illegal built-in/module combinations.
- Study notes: The selected `FW_LOADER` matches the heavy firmware-loading logic in `myri10ge.c`.

# Research: sources/bpf-next/drivers/remoteproc/st_remoteproc.c

Source group: `group-003137-195cb0233001`
Grouped report: `Docs/researches/groups/group-003137-195cb0233001_research.md`

## `sources/bpf-next/drivers/remoteproc/st_remoteproc.c`
- STMicroelectronics platform driver for ST40/ST231 remote processors using reset controls, a boot-address syscon, reserved-memory carveouts, and mailbox-based virtqueue kicks.
- Important symbols: `struct st_rproc_config`, `st_rproc_parse_fw()` (reserved-memory registration plus ELF resource table load), `st_rproc_start()/stop()`, `st_rproc_kick()`, DT match data `st40_rproc_cfg` / `st231_rproc_cfg`.
- Dependencies: clocks, reset controller, mailbox framework, syscon/regmap, reserved-memory DT helpers, and default ELF helpers from the core.
- Integration role: supplies a non-IOMMU remoteproc backend where firmware segments are loaded into reserved regions mapped with `ioremap_wc`; boot address is programmed via syscon before releasing resets/clocks.
- Risks: `st_rproc_parse_fw()` treats all reserved-memory regions as carveouts based on naming convention, especially `"vdev0buffer"`; start error unwinding appears to assert `sw_reset` in the power-reset failure path, which deserves scrutiny; mailbox support is optional, so control-only use is allowed.
- Study notes: this is a good example of a driver that customizes `.parse_fw` to derive carveouts from DT rather than from firmware requests alone.

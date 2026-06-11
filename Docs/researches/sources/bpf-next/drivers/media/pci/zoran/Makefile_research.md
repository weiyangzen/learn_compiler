# Research: sources/bpf-next/drivers/media/pci/zoran/Makefile

Source group: `group-002177-e2e5f35a6eac`
Grouped report: `Docs/researches/groups/group-002177-e2e5f35a6eac_research.md`

## `sources/bpf-next/drivers/media/pci/zoran/Makefile`
- Purpose: object composition for the `zr36067` module.
- Important symbols/config: base objects are `zoran_device.o`, `zoran_driver.o`, `zoran_card.o`, `videocodec.o`; `zr36050.o` and `zr36016.o` are added only with `CONFIG_VIDEO_ZORAN_DC30`; `zr36060.o` is added with `CONFIG_VIDEO_ZORAN_ZR36060`.
- Dependencies/integration: mirrors Kconfig choices and the runtime codec bus in `videocodec.c`.
- Risks: runtime attachment logic in `zoran_card.c` assumes the relevant codec implementation was compiled in; otherwise setup fails with explicit errors.
- Study notes: this confirms that codec “modules” here are linked into the same top-level kernel module, then registered into an internal bus at runtime.

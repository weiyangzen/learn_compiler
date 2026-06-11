# Research: sources/bpf-next/include/linux/platform_data/hsmmc-omap.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/hsmmc-omap.h`
- OMAP HSMMC platform-data definition.
- Important symbols: controller quirk flags (`OMAP_HSMMC_*`), `struct omap_hsmmc_dev_attr`, and `struct omap_hsmmc_platform_data` with bus caps, PM caps, voltage/feature flags, register offset, OCR mask, and naming/version fields.
- Integration role: board/SoC code supplies controller capabilities and board wiring constraints to the MMC host driver.
- Risks/study notes: several booleans affect power sequencing and regulator handling (`nonremovable`, `no_regulator_off_init`), so incorrect values can cause boot/storage failures. Feature bits mix SoC integration facts and driver behavior toggles.

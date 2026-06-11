# Research: sources/bpf-next/include/linux/platform_data/spi-omap2-mcspi.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/spi-omap2-mcspi.h`
Purpose: OMAP McSPI controller/device platform data. Key symbols: register offset macro, pin-direction constants, `struct omap2_mcspi_platform_config`, and `struct omap2_mcspi_device_config { turbo_mode }`. Integration role is setting controller-wide chip-select count/register offset/pin dir and per-device turbo mode. Risks/study: `pin_dir` meaning is encoded as a single bit; register offset differs on OMAP4.

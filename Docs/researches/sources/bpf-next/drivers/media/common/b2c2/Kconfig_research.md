# Research: sources/bpf-next/drivers/media/common/b2c2/Kconfig

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/common/b2c2/Kconfig`
- Purpose: configuration for the shared FlexCop support layer used by B2C2 PCI/USB DVB devices.
- Important symbols/config: `DVB_B2C2_FLEXCOP` tristate depends on `DVB_CORE && I2C` and either PCI or USB front-end drivers; auto-selects many demod/tuner helper modules when `MEDIA_SUBDRV_AUTOSELECT` is on.
- Integration role: this is a shared core selected by bus-specific drivers, plus a debug bool.

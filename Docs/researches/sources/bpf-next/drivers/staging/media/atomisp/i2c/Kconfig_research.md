# Research: sources/bpf-next/drivers/staging/media/atomisp/i2c/Kconfig

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/i2c/Kconfig`
- Purpose: defines AtomISP-specific sensor-driver options for OV2722 and GC2235.
- Key symbols/config: `VIDEO_ATOMISP_OV2722` and `VIDEO_ATOMISP_GC2235`, both `tristate`, `depends on ACPI`, `I2C`, and `VIDEO_DEV`.
- Dependencies/integration: help text explicitly says these only work with AtomISP.
- Risks/study notes: sensor drivers are not positioned as standalone generic drivers.

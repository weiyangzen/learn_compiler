# Research: sources/bpf-next/drivers/mfd/ti_am335x_tscadc.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/ti_am335x_tscadc.c`
**Purpose:** TI AM335x/AM437x touchscreen or magnetic-reader plus ADC parent, sharing the sequencer between subfunctions and spawning TSC/MAG and ADC children. **Key symbols:** exported sequencer coordination helpers `am335x_tsc_se_set_cache()`, `...set_once()`, `...adc_done()`, `...clr()`, `ti_tscadc_probe()`, runtime PM and clock-divider setup. **Dependencies/integration:** MMIO regmap parent; DT children `tsc`/`adc` determine channel counts and step usage, and child MFD cells receive a pointer to `struct ti_tscadc_dev`. **Risks/study notes:** the reg-lock plus waitqueue protocol is the key integration surface, preventing ADC subdriver operations from colliding with touchscreen sequencer usage; step-count validation and dual DT spelling support (`coordinate` typo fallback) are notable quirks.

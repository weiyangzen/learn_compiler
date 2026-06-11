# Research: sources/bpf-next/drivers/iio/adc/Makefile

Source group: `group-001924-83e469ee902f`
Grouped report: `Docs/researches/groups/group-001924-83e469ee902f_research.md`

## `sources/bpf-next/drivers/iio/adc/Makefile`
- Purpose: object build map for IIO ADC drivers.
- Important symbols/configuration: `obj-$(CONFIG_88PM886_GPADC) += 88pm886-gpadc.o` ties the Marvell driver to its Kconfig symbol; the file also shows composite objects such as `xilinx-xadc-y := ...`.
- Dependencies/integration: this is the final build-system glue after Kconfig symbol selection.
- Risks: like Kconfig, ordering is expected to stay alphabetical; missing or mismatched object names will silently orphan a configured driver from the build.
- Study notes: use this file to confirm module/object naming when tracing from Kconfig symbol to compiled artifact.

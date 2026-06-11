# Research: sources/bpf-next/drivers/iio/adc/Kconfig

Source group: `group-001924-83e469ee902f`
Grouped report: `Docs/researches/groups/group-001924-83e469ee902f_research.md`

## `sources/bpf-next/drivers/iio/adc/Kconfig`
- Purpose: top-level Kconfig menu for IIO ADC drivers.
- Important symbols/configuration: adds `config 88PM886_GPADC` with `depends on MFD_88PM886_PMIC`, `default MFD_88PM886_PMIC`, and module name `88pm886-gpadc`; also contains the broader ADC-driver inventory and shared helper configs such as `IIO_ADC_HELPER` and `AD_SIGMA_DELTA`.
- Dependencies/integration: this is the build-time entry point that makes `88pm886-gpadc.c`, `ab8500-gpadc.c`, `ad4000.c`, and peers selectable; corresponding `select` lines pull in IIO buffering, regmap, SPI offload, etc.
- Risks: ordering is explicitly required to stay alphabetical; help text and defaults form user-visible kernel config ABI. Mis-specified `depends on` / `select` relationships here can break otherwise-correct drivers.
- Study notes: for this work item, the `88PM886_GPADC` entry is the new/locally relevant hook tying the driver into the build.

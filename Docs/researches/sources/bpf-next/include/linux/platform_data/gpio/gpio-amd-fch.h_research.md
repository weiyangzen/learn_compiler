# Research: sources/bpf-next/include/linux/platform_data/gpio/gpio-amd-fch.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/gpio/gpio-amd-fch.h`
- Platform-data for AMD FCH GPIO exposure.
- Important symbols: driver name `AMD_FCH_GPIO_DRIVER_NAME`, a set of register index macros for selected GPIOs, and `struct amd_fch_gpio_pdata` with register/name arrays.
- Integration role: lets platform code publish a subset of FCH GPIO registers with stable naming.
- Risks/study notes: the platform data uses parallel arrays (`gpio_reg`, `gpio_names`) indexed by `gpio_num`; mismatched lengths/order will mislabel pins. The header encodes only register indices, not richer pin capabilities.

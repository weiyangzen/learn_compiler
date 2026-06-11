# Research: sources/bpf-next/drivers/clk/bcm/clk-bcm281xx.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-bcm281xx.c`
Purpose: BCM281xx KONA clock topology description for multiple CCUs and peripherals. Important symbols: CCU data blocks (`root_ccu_data`, `aon_ccu_data`, `hub_ccu_data`, `master_ccu_data`, `slave_ccu_data`) and many `peri_clk_data` descriptors for SDIO, USB, UART, SSP, BSC, PWM, etc. Dependencies: `clk-kona.h` macro DSL and DT clock IDs from `bcm281xx.h`. Integration/risk/study notes: this is another declarative file consumed by `kona_dt_ccu_setup()` through `CLK_OF_DECLARE`; study it as a register/clock map, with risks concentrated in selector/divider/trigger field encodings and index alignment with the DT binding.

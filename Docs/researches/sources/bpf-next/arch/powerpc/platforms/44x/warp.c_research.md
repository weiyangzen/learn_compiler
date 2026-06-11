# Research: sources/bpf-next/arch/powerpc/platforms/44x/warp.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/warp.c`
Purpose: machine support for `pika,warp`, plus board-specific POST reporting and optional DTM/thermal emergency handling when `CONFIG_SENSORS_AD7414` is enabled. Important symbols: generic machine definition and OF probe, `warp_post_info()` reading FPGA POST registers, LED handoff via `pika_setup_leds()`, thermal IRQ path `temp_isr()`, DTM worker thread `pika_dtm_thread()`, and late init `pika_dtm_start()`. Dependencies include OF/I2C/GPIO/platform-device APIs, kthreads, and FPGA MMIO. Integration role: core machine bring-up is generic 44x/UIC, then late init either reports POST only or starts the DTM monitoring thread and critical-temperature shutdown path. Risks/study notes: thermal shutdown loops forever with local IRQs disabled, LED setup bypasses DT-led registration intentionally, and several hardware addresses/bit meanings are board-specific and undocumented in code beyond comments.

# Research: sources/bpf-next/arch/mips/dec/platform.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/platform.c`
Purpose: registers the DEC RTC as a `rtc_cmos` platform device. Key symbols: `dec_rtc_resources`, `dec_rtc_info`, `dec_rtc_device`, `dec_add_devices()`, `device_initcall`. Dependencies/integration: relies on `RTC_PORT(0)` plus global `dec_kn_slot_size` set during DEC PROM identification; feeds `cmos_rtc_board_info` to the generic CMOS RTC driver. Risks/study: resource sizing is entirely derived from prior platform init, so wrong slot size/base propagates directly into the registered MMIO region.

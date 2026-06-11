# Research: sources/bpf-next/drivers/rtc/rtc-ti-k3.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ti-k3.c`
- Purpose/integration: TI K3 RTC driver using regmap fields, 48-bit second counters, alarm IRQs, calibration via RTC offset API, and scratch registers exposed through NVMEM.
- Key symbols/deps: `k3rtc_configure()` handles lock/unlock, erratum-aware boot assumptions, 32 kHz sync mode, and IRQ cleanup; `k3rtc_fence()` is the core cross-domain synchronization primitive; `read_offset/set_offset` map ppb offsets to hardware compensation register units; depends on regmap-field, clocks (`osc32k`, `vbus`), SoC identification, threaded IRQs.
- Risks/study notes: this driver is dominated by hardware-domain synchronization and TI erratum i2327 handling; correctness depends on respecting 32 kHz fence timing and on bootloader behavior for affected SoCs.

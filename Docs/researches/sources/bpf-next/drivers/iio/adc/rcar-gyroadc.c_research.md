# Research: sources/bpf-next/drivers/iio/adc/rcar-gyroadc.c

Source group: `group-001934-86df434ddee7`
Grouped report: `Docs/researches/groups/group-001934-86df434ddee7_research.md`

## `sources/bpf-next/drivers/iio/adc/rcar-gyroadc.c`
- Renesas R-Car GyroADC controller driver for external ADC frontends. It does not program per-request conversions; instead it configures the controller once, starts continuous sampling, and exposes register snapshots through IIO.
- Child DT nodes determine operating mode and channel layout using `rcar_gyroadc_child_match[]`: mode 1 for Fujitsu `mb88101a`, mode 2 for several SPI ADCs, and mode 3 for Maxim parts. `rcar_gyroadc_parse_subdevs()` enforces that all populated children use the same mode and collects per-channel `vref` regulators.
- Hardware setup is in `rcar_gyroadc_hw_init()` / `rcar_gyroadc_hw_start()` / `rcar_gyroadc_hw_stop()`. Clock timing depends on mode and IF clock rate, and mode selection also determines sample width and the static IIO channel table.
- Integration includes runtime PM, clocks, optional extra interrupt block handling for model `r8a7792`, and a debugfs register accessor. Raw reads use `iio_device_claim_direct()` and runtime resume to safely snapshot the continuously updated data registers.
- This file is controller-centric: it bridges DT-described external ADC topology into a single IIO device rather than implementing a conventional on-chip SAR conversion flow.
- Risks/study notes: the probe code temporarily rewrites `dev->of_node` to fetch child regulators, which is unusual and fragile if helpers assume a stable node. Missing `vref` on any declared child aborts probe. Returned raw samples are snapshots from continuously running hardware, not tightly synchronized single-shot conversions.

# Research: sources/bpf-next/drivers/thermal/ti-soc-thermal/ti-bandgap.c

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/ti-bandgap.c`
- Purpose: main TI SoC bandgap platform driver implementing register access, temperature conversion, IRQ handling, power/clock management, DT binding, and suspend/resume context handling.
- Important symbols: low-level helpers `ti_bandgap_readl/writel`, `RMW_BITS`; temperature path `ti_bandgap_read_temp()`, `ti_bandgap_read_temperature()`, `ti_bandgap_adc_to_mcelsius()`; interval/trend APIs; IRQ handlers `ti_bandgap_talert_irq_handler()` and `ti_bandgap_tshut_irq_handler()`; driver lifecycle `ti_bandgap_probe/remove`; PM helpers `ti_bandgap_save_ctxt()/restore_ctxt()`.
- Dependencies: broad kernel subsystems (`clk`, GPIO, IRQ, OF/platform, CPU PM, runtime PM, reboot) plus local `ti-bandgap.h`; SoC-specific `ti_bandgap_data` objects come from OF match table entries gated by Kconfig.
- Integration role: reusable execution engine driven by per-SoC data tables; exposes sensors/cooling through callbacks stored in `ti_bandgap_data`.
- Risks: `RMW_BITS` depends on masks/offset members being valid for the selected feature set; wrong data tables would silently corrupt unrelated registers. `ti_bandgap_tshut_init()` logs IRQ request failure but always returns `0`, so probe may continue after a failed `request_irq()`. Clock enable/set-rate error handling is permissive in places. Readout correctness on DRA7 relies on the errata triple-read helper.
- Study notes: probe sequence is data driven: build config from DT, power on, set thresholds/counters, enable continuous mode if needed, expose cooling/sensors, then finally enable TALERT IRQs. `soc_no_cpu_notifier` suppresses CPU PM notifier on OMAP4430 due to DTEMP corruption risk.

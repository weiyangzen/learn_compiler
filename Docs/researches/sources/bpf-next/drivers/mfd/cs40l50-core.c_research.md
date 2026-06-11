# Research: sources/bpf-next/drivers/mfd/cs40l50-core.c

Source group: `group-002286-356903f1fb94`
Grouped report: `Docs/researches/groups/group-002286-356903f1fb94_research.md`

## `sources/bpf-next/drivers/mfd/cs40l50-core.c`

- Purpose: transport-independent MFD core for the CS40L50 haptics device; sets up regmap/IRQ/DSP/runtime-PM, loads firmware asynchronously, and instantiates `cs40l50-codec` and `cs40l50-vibra` children after DSP bringup.
- Important symbols/configuration: `cs40l50_regmap` exports a 32-bit big-endian regmap; `cs40l50_irq_chip` maps 8 hardware/DSP IRQs over 22 status/mask registers with `runtime_pm = true`; `cs40l50_dsp_write()` retries queue writes and polls for DSP ACK; `cs40l50_dsp_regions[]` describes HALO PM/XM/YM memory windows; `cs40l50_internal_vamp_config[]` and `cs40l50_irq_mask_override[]` are applied both to live registers and the DSP power-on write sequence.
- Dependencies/integration: relies on Cirrus DSP firmware helpers (`cs_dsp_*`, `wmfw.h`), Linux regmap IRQ, regulators, GPIO reset, runtime PM, and constants/struct layout from `linux/mfd/cs40l50.h`; `cs40l50_probe()` is the common entry used by the I2C/SPI frontends.
- Risks: firmware download is split across nested `request_firmware_nowait()` callbacks, so failure paths are asynchronous; the global mutable `cs40l50_irqs[]` stores per-device `virq` values in static storage, which is awkward if multiple instances exist; many `regmap_write()` calls in MCU/DSP flows do not check return values; firmware pointers are released after initial bringup, so any later reuse of `cs40l50->fw/bin` would need scrutiny.
- Study notes: the DSP lifecycle is `init -> request wmfw -> optional wavetable -> reset_dsp -> run -> post_run`; runtime suspend/resume is implemented as DSP queue commands (`ALLOW_HIBER` / `PREVENT_HIBER`) instead of fully powering down the chip.

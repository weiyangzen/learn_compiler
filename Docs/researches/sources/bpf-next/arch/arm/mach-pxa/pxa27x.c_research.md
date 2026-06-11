# Research: sources/bpf-next/arch/arm/mach-pxa/pxa27x.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/pxa27x.c`
Purpose: PXA27x SoC support covering PM, IRQ/wakeup, AC97 reset workaround, map-io, power-I2C registration, DMA maps, and legacy device creation. Key symbols/config: `pxa27x_clear_otgph()`, `pxa27x_configure_ac97reset()`, `pxa27x_cpu_pm_fns`, `pxa27x_set_wake()`, `pxa27x_set_i2c_power_info()`, `devices[]`, and `pxa27x_dma_pdata`. Dependencies/integration: layers on `irq.c`, `mfp-pxa2xx`, UDC/OHCI/ASoC platform devices, and PM suspend assembly stubs; initialized at `postcore_initcall`. Risks/study notes: suspend code explicitly preserves/restores `acc0` when `IWMMXT` is absent; wake policy includes keypad and USB special cases; enabling power I2C temporarily disables local IRQs to set `PCFR_PI2CEN`.

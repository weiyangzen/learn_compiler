# Research: sources/bpf-next/drivers/iio/adc/nxp-sar-adc.c

Source group: `group-001933-dfc0ba2c5fd2`
Grouped report: `Docs/researches/groups/group-001933-dfc0ba2c5fd2_research.md`

## `sources/bpf-next/drivers/iio/adc/nxp-sar-adc.c`
- Purpose: feature-rich NXP SAR ADC driver for S32G2-class hardware, supporting direct reads, triggered buffering, and cyclic DMA-backed software buffering.
- Important symbols/config: register macros are parameterized by base/channel; `nxp_sar_adc_calibration()` powers up, starts calibration, and polls `MSR`; `nxp_sar_adc_read_channel()` enables one channel, arms IRQs, starts raw mode, and waits on completion; buffered capture has two paths: interrupt-driven triggered mode and cyclic DMA mode (`nxp_sar_adc_start_cyclic_dma()`, `nxp_sar_adc_dma_cb()`).
- Dependencies: MMIO, clock framework, DMAEngine, IIO triggered-buffer APIs, completion/spinlock primitives, PM suspend/resume.
- Integration role: SoC ADC block driver that sets documented reset values manually, calibrates at probe, and exposes `INDIO_DIRECT_MODE | INDIO_BUFFER_SOFTWARE`.
- Risks/study notes: buffer code assumes enabled channels live in the low 8-bit group and uses `*active_scan_mask` directly for hardware masks; DMA callback reconstructs channel groups from a circular buffer and relies on residue semantics that the comment explicitly calls fragile; calibration failure is logged but probe continues because `dev_err_probe()` return is discarded, so devices may register with a failed calibration state.

# Research: sources/bpf-next/drivers/iio/adc/sd_adc_modulator.c

Source group: `group-001935-28a9461edaa5`
Grouped report: `Docs/researches/groups/group-001935-28a9461edaa5_research.md`

## `sources/bpf-next/drivers/iio/adc/sd_adc_modulator.c`
- Purpose: minimal sigma-delta modulator driver that supports both legacy IIO-device registration and the newer IIO-backend registration path.
- Important symbols/config: backend mode is enabled by presence of `#io-backend-cells`; backend ops only implement enable/disable and scale/offset reads. Legacy mode registers a single 1-bit voltage channel with `INDIO_BUFFER_HARDWARE`.
- Dependencies/integration: optional `vref` regulator, IIO backend framework (`struct iio_backend_info`), and standard platform DT matching on `"sd-modulator"` / `"ads1201"`.
- Risks: the legacy path references `iio_sd_mod_iio_info`, which is only forward-declared in this file; its definition is not visible in the provided snippet, so this unit depends on an out-of-scope symbol resolution path. Backend mode reports only `vref_mv` scale and zero offset; no raw read path exists here.
- Study notes: the file is mostly an adapter layer; real sampling/bitstream handling is expected elsewhere in the IIO backend consumer path.

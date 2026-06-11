# Research: sources/bpf-next/drivers/input/touchscreen/tsc2007_iio.c

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/input/touchscreen/tsc2007_iio.c`
- Purpose: optional IIO companion exposing raw TSC2007 measurements and derived resistance through standard IIO channels.
- Important symbols: `tsc2007_iio_channel[]` defines X/Y/Z1/Z2/AUX/RT/PEN/TEMP0/TEMP1 channels; `tsc2007_read_raw()` reads controller values under `tsc->mlock` and always powers the ADC back down with `PWRDOWN`.
- Dependencies: IIO core plus the shared TSC2007 functions/macros from `tsc2007.h`.
- Integration role: `tsc2007_iio_configure()` allocates/registers a direct-mode IIO device and attaches it to the touchscreen device.
- Risks/study notes: raw reads share the same hardware as the IRQ path, so the mutex is essential; only `IIO_CHAN_INFO_RAW` is supported, and there is no scaling metadata.

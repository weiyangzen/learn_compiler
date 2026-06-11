# Research: sources/bpf-next/include/linux/iio/iio-gts-helper.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/iio-gts-helper.h`
Purpose: helper API for gain/time/scale conversions, mainly for light sensors where hardware gain and integration time jointly determine scale.  
Important symbols: `struct iio_gain_sel_pair`, `struct iio_itime_sel_mul`, and `struct iio_gts` model lookup tables and derived scale tables; inline find/validate helpers map between selectors, gains, and times; many exported functions derive scales and compatible settings.  
Dependencies/integration: depends on `linux/types.h` and `struct device`; intended to be initialized with `devm_iio_init_iio_gts()` and then reused by sensor drivers’ `read_raw`/`write_raw`/`read_avail` paths.  
Risks/study notes: selector/gain/time tables are assumed internally consistent; negative values are reserved for errors, and some helpers return `-EINVAL`, so callers must not conflate valid zero/positive settings with error codes.

# Research: sources/bpf-next/drivers/iio/adc/ad7606_bus_iface.h

Source group: `group-001928-34a48ab8b7ae`
Grouped report: `Docs/researches/groups/group-001928-34a48ab8b7ae_research.md`

## `sources/bpf-next/drivers/iio/adc/ad7606_bus_iface.h`
- Purpose: minimal platform-data interface for backend-backed parallel register access.
- Important symbols: `ad7606_platform_data` with `bus_reg_read()` and `bus_reg_write()` callbacks operating on an `iio_backend`.
- Integration role: used by the parallel/backend path to bridge core register operations into board/platform-specific backend register transactions.
- Dependencies: only forward-declares `struct iio_backend`; no code.
- Risks/study notes: this is legacy-style platform data, so users of the backend parallel path must provide these callbacks correctly or the reg access path in `ad7606_par.c` has nothing to call.

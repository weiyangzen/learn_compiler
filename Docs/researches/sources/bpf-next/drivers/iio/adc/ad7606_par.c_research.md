# Research: sources/bpf-next/drivers/iio/adc/ad7606_par.c

Source group: `group-001928-34a48ab8b7ae`
Grouped report: `Docs/researches/groups/group-001928-34a48ab8b7ae_research.md`

## `sources/bpf-next/drivers/iio/adc/ad7606_par.c`
- Purpose: platform/parallel-bus frontend for the AD7606 core, with two data paths: raw parallel memory reads and backend-driven operation.
- Important symbols: `ad7606_par16_read_block()` and `ad7606_par8_read_block()` read sample words via `insw`/`insb`; `ad7606_bi_bops` adds backend/reg-access hooks; `ad7606_par_probe()` selects backend vs 8-bit vs 16-bit bus ops.
- Integration role: maps platform IDs/OF compatibles to exported `ad7606_chip_info` objects, then delegates the real device bring-up to `ad7606_probe()`.
- Dependencies: `ad7606.h`, `ad7606_bus_iface.h`, IIO backend APIs, platform resources/IRQ, and optional `gpio_frstdata` synchronization checking from the core state.
- Risks/study notes: FRSTDATA handling is the only visible data-alignment recovery mechanism on the raw parallel path; backend register access assumes valid `platform_data` callbacks when backend mode is selected.

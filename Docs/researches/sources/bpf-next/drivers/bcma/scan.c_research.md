# Research: sources/bpf-next/drivers/bcma/scan.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/bcma/scan.c`
Purpose: EROM scanner that discovers BCMA cores, decodes their IDs/ports/wrappers, maps SoC MMIO, and builds `bcma_bus->cores`.

Important symbols/configuration: device-name tables for logging; low-level EROM parsers (`bcma_erom_get_*`, `bcma_erom_is_*`, `bcma_erom_skip_component`); `bcma_get_next_core`; `bcma_detect_chip`; `bcma_bus_scan`.

Dependencies/integration: uses `scan.h` bitfield definitions, host-specific window switching via `bcma_scan_switch_core`, and `bcma_prepare_core` from `main.c`. On SoC hosts it `ioremap`s per-core `io_addr`/`io_wrap`.

Risks: parser is format-sensitive and uses many sentinel-style return codes (`-ENODEV`, `-ENXIO`, `-ESPIPE`); only a bounded EROM window is scanned; the SoC cleanup path calls `iounmap(eromptr)` after `eromptr` has advanced, which is worth auditing.

Study notes: duplicate core IDs are assigned increasing `core_unit` values by searching the list in reverse; wrappers are optional only for a small allowlist of cores.

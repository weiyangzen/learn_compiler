# Research: sources/bpf-next/drivers/misc/cardreader/rtsx_pcr.h

Source group: `group-002302-83ac020a1d3f`
Grouped report: `Docs/researches/groups/group-002302-83ac020a1d3f_research.md`

## `sources/bpf-next/drivers/misc/cardreader/rtsx_pcr.h`
- Purpose: Shared declarations/macros for the Realtek PCIe card-reader family.
- Important symbols/config:
  - Clocking constants: `MIN_DIV_N_PCR`, `MAX_DIV_N_PCR`, `SSC_CLOCK_STABLE_WAIT`.
  - Default LTR timings and assorted chip-specific efuse/PM register constants used by multiple implementations.
  - Vendor-setting decode helpers for older/generic chips and `map_sd_drive()`.
  - Prototypes for all `*_init_params()` functions and generic OCP/LTR/OOBS helpers.
- Dependencies/integration:
  - Included by chip backends and the generic PCR core.
- Risks:
  - Mixed generic and chip-local macros make this header a dense dependency surface; accidental reuse across chip families is easy.
- Study notes: Use it as the cross-family glossary when reading `rtsx_pcr.c` and chip-specific backends.

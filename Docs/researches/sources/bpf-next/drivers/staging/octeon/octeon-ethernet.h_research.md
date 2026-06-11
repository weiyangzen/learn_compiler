# Research: sources/bpf-next/drivers/staging/octeon/octeon-ethernet.h

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/octeon/octeon-ethernet.h`
- Purpose: main internal header describing driver-private state and cross-file entry points.
- Key symbols: `struct octeon_ethernet` (port, queue, FAU base, mode, PHY mode, TX free lists, cached link state, periodic work, OF node) plus prototypes for all common/mode-specific helpers.
- Dependencies/integration: includes real Octeon headers under `CONFIG_CAVIUM_OCTEON_SOC`, otherwise falls back to `octeon-stubs.h` for build coverage.
- Study notes: `cvm_oct_device[]`, `pow_*` globals, and `rx_napi_weight` are shared driver state exported through this header.

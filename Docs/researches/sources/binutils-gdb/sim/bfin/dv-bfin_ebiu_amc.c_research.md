# Research: sources/binutils-gdb/sim/bfin/dv-bfin_ebiu_amc.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_ebiu_amc.c`
Implements the async memory controller portion of the EBIU, with family-specific register layouts (`bf50x`, `bf53x`, `bf54x`) over one common struct and callback-selected read/write handlers. The most important behavior is `bfin_ebiu_amc_write_amgctl()`, which detaches/reattaches external banks in simulator core memory using `sim_core_attach/detach`, and `bfin_ebiu_amc_attach_address_callback()`, which records bank slave devices. It integrates external memory/peripheral banks into the address map, but many registers are stubs (`mode`, `fctl`, `mbsctl`, `arbstat`), `mmr_names` is a process-global pointer rather than per-instance state, and the implementation relies on struct layout arithmetic matching MMR layout exactly.

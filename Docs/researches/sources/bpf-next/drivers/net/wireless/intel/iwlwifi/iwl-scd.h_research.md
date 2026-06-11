# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-scd.h

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-scd.h`
- Purpose: small scheduler-control helper layer for queue chaining, aggregation, FIFO activation, and per-queue register address calculations.
- Important symbols: `iwl_scd_txq_set_chain()`, `iwl_scd_txq_enable_agg()`, `iwl_scd_disable_agg()`, `iwl_scd_activate_fifos()`, `SCD_QUEUE_WRPTR()`, `SCD_QUEUE_RDPTR()`, `SCD_QUEUE_STATUS_BITS()`, `iwl_scd_txq_set_inactive()`.
- Dependencies: `iwl-io.h` PRPH write helpers and SCD register definitions from `iwl-prph.h`.
- Integration role: convenience interface for queue setup/teardown in transport or opmode code configuring TX queues.
- Risks/study notes: queue address helpers special-case `<20` vs higher queues and warn on overflow; `iwl_scd_disable_agg()` writes zero mask through `iwl_set_bits_prph()`, which is unusual and worth tracing if behavior seems odd.

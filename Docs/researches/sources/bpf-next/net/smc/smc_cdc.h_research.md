# Research: sources/bpf-next/net/smc/smc_cdc.h

Source group: `group-004140-985e3e2243ae`
Grouped report: `Docs/researches/groups/group-004140-985e3e2243ae_research.md`

## `sources/bpf-next/net/smc/smc_cdc.h`
- Purpose: wire-format and helper header for CDC messages and cursor manipulation.
- Important symbols/configuration:
  - Message types: `SMC_CDC_MSG_TYPE`.
  - Network-order structs: `union smc_cdc_cursor`, `struct smc_cdc_msg`.
  - SMC-D format: `union smcd_cdc_cursor`, `struct smcd_cdc_msg`.
  - Cursor helpers: `smc_curs_add()`, `smc_curs_copy*()`, `smc_curs_diff()`, `smc_curs_comp()`, `smc_curs_diff_large()`.
  - Host/network conversion helpers: `smc_host_msg_to_cdc()`, `smc_cdc_msg_to_host()`, `smcr_cdc_msg_to_host()`, `smcd_cdc_msg_to_host()`.
  - Pending-TX metadata: `struct smc_cdc_tx_pend`.
- Dependencies:
  - Depends on `smc.h`, `smc_core.h`, `smc_wr.h`.
  - Consumed directly by `smc_cdc.c` and indirectly by send/receive/close code.
- Integration role:
  - Defines the exact data layout passed over RDMA or shared memory for CDC.
  - Encapsulates cursor-copy and conversion rules so higher layers do not manipulate atomic cursor storage directly.
- Risks:
  - Layout is transport-visible; packed/aligned structs and endianness conversions must remain exact.
  - Cursor comparison helpers assume constrained ordering properties; misuse would corrupt flow-control accounting.
- Study notes:
  - The host-side CDC representation in `smc.h` and wire-side CDC representation here are deliberately separate.
  - `smc_curs_diff()` vs `smc_curs_diff_large()` matters: one assumes delta <= buffer size, the other tolerates larger wrap distance.

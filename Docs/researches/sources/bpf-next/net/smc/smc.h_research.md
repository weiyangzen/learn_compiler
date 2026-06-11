# Research: sources/bpf-next/net/smc/smc.h

Source group: `group-004140-985e3e2243ae`
Grouped report: `Docs/researches/groups/group-004140-985e3e2243ae_research.md`

## `sources/bpf-next/net/smc/smc.h`
- Purpose: central socket-layer header for SMC. It defines protocol/version constants, socket and connection state, shared cursor/control structures, and core function prototypes used across the subsystem.
- Important symbols/configuration:
  - Versions/protocol IDs: `SMC_V1`, `SMC_V2`, `SMC_RELEASE`, `SMCPROTO_SMC`, `SMCPROTO_SMC6`.
  - Socket states: `enum smc_state` covers active, listen, normal close, and abort flows.
  - CDC-facing host-side structures: `smc_wr_rx_hdr`, `smc_host_cursor`, `smc_host_cdc_msg`, producer/connection-state flag bitfields.
  - Core runtime objects: `struct smc_connection`, `struct smc_sock`.
  - Callback helpers: `smc_clcsock_user_data*()`, `smc_clcsock_replace_cb()`, `smc_clcsock_restore_cb()`.
  - Utility helpers: `hton24()/ntoh24()`, `using_ipsec()`, `smc_sock_set_flag()`.
- Dependencies:
  - Pulls in kernel socket/genetlink types and `smc_ib.h`.
  - Forms the common type contract for `af_smc.c`, `smc_cdc.*`, `smc_clc.*`, and `smc_close.*`.
- Integration role:
  - `struct smc_sock` embeds `struct sock`/`struct inet_sock` state and adds the internal TCP socket plus handshake/fallback/accept-queue metadata.
  - `struct smc_connection` is the shared transport state used by TX/RX/CDC/close logic.
- Risks:
  - Bitfields and packed/aligned cursor/control structs are ABI-sensitive across network/message formats and endianness.
  - `struct smc_sock` and `struct smc_connection` are synchronization-heavy; multiple fields are expected to be touched from softirq, process, and workqueue contexts.
- Study notes:
  - Use this header as the map for ownership: `smc_sock` owns socket-level policy and fallback state; `smc_connection` owns transport buffers, cursors, and close/abort workers.
  - The cursor helpers and `KERNEL_HAS_ATOMIC64` split explain why later code uses explicit copy helpers instead of plain assignment.

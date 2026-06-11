# Research: sources/bpf-next/net/smc/smc_close.h

Source group: `group-004140-985e3e2243ae`
Grouped report: `Docs/researches/groups/group-004140-985e3e2243ae_research.md`

## `sources/bpf-next/net/smc/smc_close.h`
- Purpose: public interface for close/abort support.
- Important symbols/configuration:
  - Timeouts: `SMC_MAX_STREAM_WAIT_TIMEOUT`, `SMC_CLOSE_SOCK_PUT_DELAY`.
  - Exported operations: `smc_close_active()`, `smc_close_shutdown_write()`, `smc_close_abort()`, `smc_close_active_abort()`, `smc_clcsock_release()`, `smc_close_wake_tx_prepared()`, `smc_close_init()`.
- Dependencies:
  - Minimal wrapper over `smc.h` plus workqueue types.
- Integration role:
  - Lets socket, TX, RX, and CDC code invoke close transitions without importing `smc_close.c` internals.
- Risks:
  - Small header, but it exposes functions that are state-machine sensitive; call sites must already hold the right socket/connection context.
- Study notes:
  - Useful as the API index before reading `smc_close.c`; most semantics live in the implementation.

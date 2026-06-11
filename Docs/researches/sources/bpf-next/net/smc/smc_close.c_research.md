# Research: sources/bpf-next/net/smc/smc_close.c

Source group: `group-004140-985e3e2243ae`
Grouped report: `Docs/researches/groups/group-004140-985e3e2243ae_research.md`

## `sources/bpf-next/net/smc/smc_close.c`
- Purpose: normal and abnormal close handling for SMC sockets, including coordination with CDC close signals, pending TX drain, passive-close work, and internal TCP socket release.
- Important symbols/configuration:
  - TCP socket cleanup: `smc_clcsock_release()`.
  - Listen cleanup: `smc_close_cleanup_listen()`.
  - Drain/wakeup helpers: `smc_close_stream_wait()`, `smc_close_wake_tx_prepared()`, `smc_close_cancel_work()`.
  - Active close/abort: `smc_close_active()`, `smc_close_active_abort()`, `smc_close_abort()`, `smc_close_final()`, `smc_close_wr()`.
  - Passive-close worker: `smc_close_passive_work()`, `smc_close_passive_abort_received()`.
  - Shutdown write-only path: `smc_close_shutdown_write()`.
  - Init hook: `smc_close_init()`.
- Dependencies:
  - Uses TX/CDC state from `smc_tx.h` and `smc_cdc.h`.
  - Driven by workqueues declared in `af_smc.c`.
- Integration role:
  - Implements the SMC socket state machine transitions after connect time.
  - Bridges socket API close/shutdown operations with CDC state flags and fallback TCP shutdown where needed.
- Risks:
  - State transitions are dense and sensitive to races with passive close, abort, or lingering TX work.
  - Some paths intentionally postpone `sock_put()`; lifetime handling depends on exact worker/caller pairing.
  - Closing listen sockets must also tear down non-accepted children and callback rewrites on the CLC socket.
- Study notes:
  - Read together with `enum smc_state` in `smc.h`.
  - `smc_close_active()` and `smc_close_passive_work()` are the two core state-machine drivers.

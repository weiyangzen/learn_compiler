# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi.c

Source group: `group-002646-60131ea31efe`
Grouped report: `Docs/researches/groups/group-002646-60131ea31efe_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi.c`

- Purpose: core Siena MCDI transport and command layer. It owns driver<->management-controller RPC setup, synchronous and asynchronous request execution, event/poll completion paths, reboot/BIST/error recovery, and a set of concrete firmware commands (board config, NVRAM, WoL, LED, reset, firmware version, RX queue flush, optional MTD-backed NVRAM access).
- Important symbols/configuration:
  - Timeouts and reboot handling: `MCDI_RPC_TIMEOUT`, `MCDI_STATUS_DELAY_*`, `SEQ_MASK`.
  - Async request envelope: `struct efx_mcdi_async_param`.
  - Lifecycle: `efx_siena_mcdi_init()`, `efx_siena_mcdi_detach()`, `efx_siena_mcdi_fini()`.
  - Core RPC flow: `efx_mcdi_send_request()`, `efx_mcdi_poll()`, `efx_mcdi_await_completion()`, `_efx_mcdi_rpc()`, `_efx_mcdi_rpc_finish()`, async variants.
  - State/mode transitions: `efx_mcdi_acquire_*()`, `efx_mcdi_release()`, `efx_siena_mcdi_mode_poll()`, `efx_siena_mcdi_mode_event()`, `efx_mcdi_abandon()`.
  - Event handlers: `efx_mcdi_ev_cpl()`, `efx_mcdi_ev_death()`, `efx_mcdi_ev_bist()`, `efx_mcdi_ev_proxy_response()`, `efx_siena_mcdi_process_event()`.
  - Optional logging under `CONFIG_SFC_SIENA_MCDI_LOGGING`; optional MTD/NVRAM update helpers under `CONFIG_SFC_SIENA_MTD`.
- Dependencies:
  - Uses NIC-type callbacks heavily via `efx->type`: request submission, response reads, reboot polling, optional reboot-detected callback, FLR handling, PTP/time sync hooks, extra firmware-version formatting.
  - Relies on protocol/layout definitions from `mcdi_pcol.h` and field helpers from the surrounding SFC driver headers.
  - Integrates with kernel wait queues, timers, spinlocks, atomic counters, MTD, PCI reset, and netdev logging.
- Integration role:
  - This is the central MCDI control plane for the Siena driver family.
  - Other driver code can issue blocking RPCs, split start/finish pairs, or queue atomic-context async commands.
  - Event processing funnels MC notifications through `efx_siena_mcdi_process_event()`, which couples transport completion with higher-level link, sensor, PTP, FLR, DMA-error, and reset flows.
  - `efx_mcdi_drv_attach()` establishes driver presence/firmware affinity early in probe and determines function flags such as primary/trusted/link-control.
  - The MTD helpers expose firmware NVRAM regions through chunked MCDI read/write/erase/update-finish transactions.
- Risks:
  - Concurrency is subtle: `state`, `mode`, `seqno`, `credits`, `iface_lock`, `async_lock`, wait queues, and timer cancellation all interact; incorrect changes can introduce double-completion or lost wakeups.
  - Recovery paths deliberately advance `seqno`/`credits` to invalidate late completions; that behavior is easy to break if refactoring.
  - Response handling depends on MCDI v1/v2 framing and exact buffer sizing/alignment assumptions.
  - Proxy-auth retry leaves the interface in `MCDI_STATE_PROXY_WAIT`; abort/release ordering matters during reboot/reset.
  - Some helpers log and schedule resets on transport errors (`-EIO`, `-EINTR`, timeout), so callers must treat many firmware faults as fatal control-plane failures rather than ordinary command errors.
- Study notes:
  - Read the RPC path in order: `efx_siena_mcdi_rpc_start()` -> `efx_mcdi_send_request()` -> completion via poll or event -> `_efx_mcdi_rpc_finish()`.
  - Track how event mode can fall back to polling on timeout and how `efx_siena_mcdi_mode_poll()`/`mode_event()` synchronize with in-flight requests.
  - The concrete command wrappers are thin and mostly encode/decode `mcdi_pcol.h` layouts; the transport logic is the harder part.

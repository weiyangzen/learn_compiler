# Research: sources/bpf-next/drivers/net/ethernet/sfc/mcdi.c

Source group: `group-002642-0ac9d5351d29`
Grouped report: `Docs/researches/groups/group-002642-0ac9d5351d29_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi.c`
- Purpose: core Management Controller to Driver Interface (MCDI) transport for Solarflare NICs. It owns request lifecycle, command framing, response parsing, reboot/assertion handling, reset escalation, proxy authorization flow, and a large set of firmware-facing helper RPCs (board config, NVRAM, WoL, workarounds, privilege mask, LED, reset).
- Important symbols/config:
  - `struct efx_mcdi_async_param`: queued async RPC metadata plus inline request/response storage.
  - Timeout and reboot timing constants: `MCDI_RPC_TIMEOUT`, `MCDI_STATUS_DELAY_*`, `SEQ_MASK`.
  - State/mode transitions are implemented through `efx_mcdi_acquire_*`, `efx_mcdi_release`, `efx_mcdi_complete_sync`, `efx_mcdi_complete_async`.
  - Transport entry points: `efx_mcdi_rpc[_quiet]`, `efx_mcdi_rpc_start`, `efx_mcdi_rpc_finish`, `efx_mcdi_rpc_async`.
  - Event/poll completion paths: `efx_mcdi_poll`, `efx_mcdi_ev_cpl`, `efx_mcdi_mode_poll`, `efx_mcdi_mode_event`.
  - Failure paths: `efx_mcdi_ev_death`, `efx_mcdi_ev_bist`, `efx_mcdi_abandon`.
  - Protocol version split is in `efx_mcdi_send_request()` and `efx_mcdi_read_response_header()` for MCDI v1 vs v2 extended commands.
- Dependencies:
  - Heavy reliance on `efx->type` firmware hooks such as `mcdi_request`, `mcdi_read_response`, `mcdi_poll_response`, `mcdi_poll_reboot`, `mcdi_reboot_detected`.
  - Uses protocol layout macros from `mcdi_pcol.h` and accessor helpers from `mcdi.h`.
  - Integrates with PCI reset, driver reset scheduling, queue drain accounting, link/PTP/sensor handlers, and optional logging via `CONFIG_SFC_MCDI_LOGGING`.
- Integration role:
  - This is the central firmware RPC layer used by higher-level subsystems like queue setup, filter programming, hwmon, and flash/NVRAM management.
  - It bridges shared-memory/event-based firmware ABI to synchronous kernel call sites and limited async call sites.
- Risks:
  - Concurrency is subtle: `iface_lock`, `async_lock`, waitqueues, timer callback, and seqno/credit handling must stay consistent or completions can be misattributed.
  - Timeout recovery deliberately flips mode to `MCDI_MODE_FAIL` and schedules reset; callers must tolerate fail-fast behavior after transport degradation.
  - Proxy auth path leaves state in `MCDI_STATE_PROXY_WAIT`; abort/reboot handling must wake `proxy_rx_wq` or callers can stall.
  - Many helpers trust firmware-reported lengths after minimum checks; ABI drift or malformed responses would surface as `-EIO`/`-EPROTO`.
- Study notes:
  - Read the flow in this order: `efx_mcdi_rpc_start` -> `efx_mcdi_send_request` -> `efx_mcdi_poll`/`efx_mcdi_await_completion` -> `_efx_mcdi_rpc_finish`.
  - Then study event recovery: `efx_mcdi_process_event`, `efx_mcdi_ev_death`, `efx_mcdi_abandon`.
  - The lower half of the file is a catalog of firmware commands built on the common RPC layer.

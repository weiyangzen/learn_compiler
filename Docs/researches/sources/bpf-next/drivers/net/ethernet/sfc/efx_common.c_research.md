# Research: sources/bpf-next/drivers/net/ethernet/sfc/efx_common.c

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_common.c`
- Purpose: shared core logic for MAC configuration, MTU/feature changes, monitor work, start/stop datapath, reset orchestration, PCI IO setup/teardown, representor attach/detach, and PCI error recovery.
- Key symbols: workqueue management (`efx_create_reset_workqueue()` etc.); MAC helpers (`efx_mac_reconfigure()`, `efx_set_mac_address()`, `efx_set_rx_mode()`); datapath control (`efx_start_all()`, `efx_stop_all()`, `efx_start_datapath()`); reset engine (`efx_reset_down()`, `efx_reset_up()`, `efx_reset()`, `efx_schedule_reset()`); IO setup (`efx_init_io()`, `efx_fini_io()`).
- Dependencies: central dependency hub for MCDI, channel control, PTP, filters, selftest, representors, PCI error handlers, and per-NIC callbacks.
- Integration role: provides the common operational semantics that `efx.c` invokes during probe/open/close/reset/PM.
- Risks: reset code is lock-heavy and stateful; EF100 is a special case that skips generic reset-down/up sequencing; feature and MTU changes stop and restart the full datapath; IO teardown intentionally avoids disabling the PCI device when VFs are assigned.
- Study notes: the reset path is the most important cross-cutting logic in the subset. Also note duplicated `debug` module param naming here and in `efx.c`; they are separate translation-unit statics.

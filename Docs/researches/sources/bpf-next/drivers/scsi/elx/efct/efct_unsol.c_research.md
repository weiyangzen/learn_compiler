# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_unsol.c

Source group: `group-003196-b74fead65498`
Grouped report: `Docs/researches/groups/group-003196-b74fead65498_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_unsol.c`
Purpose: handles unsolicited receive sequences from the hardware RX path, dispatching FCP commands, TMFs, and ABTS/BLS traffic either to the target stack or to discovery.

Important symbols/configuration:
- `efct_unsolicited_cb()` is the entrypoint from RX queue processing. It first tries target/FCP dispatch, then falls back to `efc_dispatch_frame()` for discovery/libefc handling.
- `efct_dispatch_frame()` examines FC header type and routes FCP to `efct_dispatch_fcp_cmd()` or BLS ABTS to `efct_node_recv_abts_frame()`.
- `efct_node_find()` looks up active target nodes via `efct->lookup` xarray keyed by `(port_fc_id,node_fc_id)`.
- FCP command path:
  - `efct_validate_fcp_cmd()`
  - `efct_populate_io_fcp_cmd()`
  - `efct_get_flags_fcp_cmd()`
  - `efct_dispatch_fcp_cmd()`
- TMF path: `efct_dispatch_unsol_tmf()`.
- ABTS path: `efct_process_abts()`, `efct_node_recv_abts_frame()`.
- `efct_sframe_common_send()` and helpers synthesize FC frames using `efct_hw_send_frame()` for task-set-full/busy and FCP response cases when no normal IO is available.

Dependencies:
- Consumes RX `efc_hw_sequence` objects from `efct_hw_queues.c`.
- Uses target-side lookup/session state from `efct_lio.h` / `efct_scsi.c`.
- Falls back to discovery library via `efc_dispatch_frame()`.

Integration role:
- This is the ingress classifier for frames arriving from firmware. It decides whether a frame belongs to target execution or discovery/control handling.

Risks:
- Some error paths return without freeing or reposting the RX sequence in-file; this depends on caller/fallback behavior being correct.
- xarray lookup happens before backend notification; comments note shutdown races.
- ABTS handling manufactures TMF/BLS responses and depends on target IO lookup/refcount timing.

Study notes:
- Follow frame ownership carefully: RX sequence is typically freed/reposted after dispatch, but some special send-frame paths retain it until completion callback.
- Task-set-full/busy is generated with SEND_FRAME when no `efct_io` can be allocated.

# Research: sources/bpf-next/drivers/net/ethernet/amd/pds_core/adminq.c

Source group: `group-002387-b06b1ce4deaf`
Grouped report: `Docs/researches/groups/group-002387-b06b1ce4deaf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/pds_core/adminq.c`
Implements AdminQ and NotifyQ completion handling plus synchronous admin command posting: `pdsc_process_notifyq`, `pdsc_process_adminq`, `pdsc_adminq_isr`, `__pdsc_adminq_post`, and exported `pdsc_adminq_post`. Dependencies are `struct pdsc_qcq`/`pdsc_queue`/`pdsc_cq`, completion objects, `adminq_lock`, interrupt credit return via `pds_core_intr_credits`, and firmware liveness checks via `pdsc_is_fw_running`; integration role is “control-plane RPC path” for the rest of `pds_core`. Risks/study notes: NotifyQ assumes monotonically increasing `eid`; timeout/error paths call `complete()` on timed-out slots and queue health work, so callers must tolerate stale completions and recovery races; AdminQ availability is guarded by `adminq_refcnt` plus state bits rather than a single explicit state machine.

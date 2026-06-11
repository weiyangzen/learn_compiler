# Research: sources/bpf-next/drivers/scsi/fnic/fnic_fcs.c

Source group: `group-003203-8801868c67e1`
Grouped report: `Docs/researches/groups/group-003203-8801868c67e1_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fnic_fcs.c`
Purpose: implements FNIC’s FCoE/FIP control-plane and raw-frame data path outside normal SCSI I/O: link transitions, frame RX/TX queuing, MAC learning, target-port add/remove, and firmware reset orchestration.

- Important symbols: `fnic_fdls_link_status_change()` transitions the local iport between `LINK_WAIT`, `FIP`, `FABRIC_DISC`; `fnic_handle_link()` serializes link event handling with `reset_in_progress`; `fnic_rq_cmpl_frame_recv()` decodes RQ completions, validates frame/error bits, and enqueues FC or FIP frames; `fdls_send_fcoe_frame()` wraps FC payloads with Ethernet/FCoE headers and may queue them during mode transitions; `fnic_fdls_register_portid()` triggers firmware FLOGI registration and moves driver state to `FNIC_IN_ETH_TRANS_FC_MODE`.
- Queueing model: RX FC frames go to `frame_queue`, FIP frames to `fip_frame_queue`, deferred TX frames to `tx_queue`, target events to `tport_event_list`, and adapter resets to module-global `reset_fnic_list`.
- Dependencies: vNIC queue/CQ APIs, DMA mapping, FDLS/FIP helpers (`fnic_fdls_disc_*`, `fdls_fip_recv_frame`, `fnic_flogi_reg_handler`, `fnic_fw_reset_handler`), FC transport (`fc_remote_port_add/delete`), and workqueues `fnic_event_queue`/`fnic_fip_queue`.
- Integration role: this is the boundary between Ethernet/FCoE wire traffic and the higher FDLS discovery/login state machine, plus the boundary between discovered remote ports and SCSI transport objects.
- Risks: substantial lock choreography (`fnic_lock`, `wq_lock`, global reset list lock) with frequent unlock/relock around blocking calls; transitional states intentionally defer work but can accumulate queued frames; `fnic_flush_tx()` iterates `tx_queue` without showing lock protection here, so correctness depends on external serialization/workqueue context.
- Study notes: track the four adapter states (`FNIC_IN_*`) together with `iport->state`; the driver distinguishes “stable data mode” from “fabric discovery mode,” and much of the complexity comes from queueing work across those transitions.

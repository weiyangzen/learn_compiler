# Research: sources/bpf-next/drivers/scsi/ibmvscsi_tgt/ibmvscsi_tgt.c

Source group: `group-003209-7c58dc056023`
Grouped report: `Docs/researches/groups/group-003209-7c58dc056023_research.md`

## `sources/bpf-next/drivers/scsi/ibmvscsi_tgt/ibmvscsi_tgt.c`
- Purpose: IBM virtual SCSI target/server driver. It accepts CRQ/SRP traffic from a client partition and bridges it into the Linux target core (`target_core_fabric` / LIO).
- Important symbols/config: globals `max_vdma_size`, `system_id`, `partition_name`, `partition_number`; the state machine revolves around `vscsi->state`/`vscsi->flags` and helpers such as `ibmvscsis_post_disconnect()`, `ibmvscsis_disconnect()`, `ibmvscsis_adapter_idle()`, `ibmvscsis_trans_event()`, `ibmvscsis_parse_command()`, `ibmvscsis_srp_cmd()`, `srp_build_response()`, and `ibmvscsis_rdma()`.
- Dependencies: VIO + PHYP hcalls (`h_reg_crq`, `h_free_crq`, `h_send_crq`, `h_copy_rdma`, `h_vioctl`), device tree, `scsi/viosrp.h`, target core fabric APIs, and SRP helper routines from `libsrp.c`.
- Integration role: module init registers a device class, a target fabric template, and a VIO driver; probe allocates CRQ memory, IU pools, timers, workqueue, IRQ/tasklet plumbing, and exposes a configfs fabric endpoint that later creates TPGs and sessions via `target_setup_session()`.
- Runtime flow: CRQ entries are consumed in tasklet context, payload IUs are pulled via remote DMA, MADs service handshake/capability paths, SRP login creates a TCM session, and SCSI/TMR work is queued to a worker that submits to LIO and later sends CRQ completions back.
- Risks: the disconnect/reconnect logic is highly stateful and explicitly works around lock-dropping races with `phyp_acr_state/phyp_acr_flags`; queue-full handling uses an hrtimer retry loop and can defer responses for long periods; RDMA error handling mixes transport recovery with command cleanup; correctness depends on a subtle split between interrupt-lock, workqueue, and tasklet contexts.
- Study notes: read this in layers: CRQ lifecycle, adapter state machine, MAD/login protocol, then target-core callbacks. The fabric ops near the end explain how the virtual adapter becomes a configfs-visible LIO fabric.

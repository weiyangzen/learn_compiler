# Research: sources/bpf-next/drivers/scsi/csiostor/csio_lnode.c

Source group: `group-003192-aa7224b90955`
Grouped report: `Docs/researches/groups/group-003192-aa7224b90955_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_lnode.c`
- Purpose: local-node (initiator/NPIV port) state machine and FCoE control-plane logic. It handles link up/down, VNP/FCF mailbox reads, FDMI registration, lnode discovery, management WR submission, and fan-out to rnodes/child lnodes.
- Important symbols/logic: lnode states `csio_lns_uninit/online/ready/offline`; firmware-event translation `fwevt_to_lnevt`; FDMI chain `csio_ln_fdmi_start()` -> `*_dhba_cbfn` -> `*_dprt_cbfn` -> `*_rhba_cbfn` -> `*_done`; mailbox readers `csio_ln_vnp_read*` and `csio_ln_read_fcf_*`; link handlers `csio_handle_link_up/down`; management WR builder/submitter `csio_ln_prep_ecwr()`, `csio_ln_mgmt_submit_wr()`, `csio_ln_mgmt_submit_req()`.
- Dependencies: hardware lock and event posting, mailbox helpers, FC CT/FDMI/ELS structs, rnode management, DMA coherent allocation, SCSI/transport async notifications.
- Integration role: this is the FC initiator control-plane brain for each local port or NPIV child. Firmware FCoE events enter here, mutate lnode state, trigger VNP/FCF reads, spawn or reuse rnodes, and eventually surface link/attribute changes to the FC transport and scanning logic.
- Risks: many paths intentionally drop and reacquire `hw->lock` around async notifications and registrations, so sequencing matters. FDMI request reuse through a single `ln->mgmt_req` assumes serialization. Link-up logic for new VNPI allocation appears subtle and worth reviewing carefully because it allocates a new lnode after dropping the lock.
- Study notes: start with `csio_fcoe_fwevt_handler()` and the lnode SM, then read FDMI submission flow separately. The file mixes state machine logic, mailbox orchestration, and payload construction.

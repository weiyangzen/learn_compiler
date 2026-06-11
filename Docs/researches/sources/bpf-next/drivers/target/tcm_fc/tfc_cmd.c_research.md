# Research: sources/bpf-next/drivers/target/tcm_fc/tfc_cmd.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/target/tcm_fc/tfc_cmd.c`
- Purpose: handles incoming FCP command frames, task management requests, and FCP status / transfer-ready responses.
- Important symbols/config: `ft_recv_req()` dispatches frame types; `ft_recv_cmd()` allocates a pre-mapped `ft_cmd`; `ft_send_work()` parses the FCP command and submits it to target core; `ft_queue_status()` builds FCP responses; `ft_write_pending()` emits TX_RDY; `ft_send_tm()` translates FCP TMF bits to TCM TMR functions.
- Dependencies: relies on libfc frame/sequence APIs and target core submission/completion APIs (`target_init_cmd`, `target_submit`, `target_submit_tmr`).
- Integration role: this is the FC ingress path from received FCP_CMND frames into target core and the egress path for SCSI status/TMF responses back onto FC exchanges.
- Risks: allocation failures fall back to BUSY/TASK_SET_FULL; bidirectional commands are explicitly unsupported; command lifetime depends on tag-pool allocation and exchange ownership; abort handling sets `cmd->aborted` but much cleanup is deferred through response/free paths.
- Study notes: trace the normal read/write path through `ft_send_work()`, then into `ft_write_pending()` or `ft_queue_data_in()`/`ft_queue_status()`. TMF behavior is isolated in `ft_send_tm()` and `ft_queue_tm_resp()`.

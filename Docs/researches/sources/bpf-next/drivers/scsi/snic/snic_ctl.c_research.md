# Research: sources/bpf-next/drivers/scsi/snic/snic_ctl.c

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic_ctl.c`
- Purpose: host/firmware control-plane logic for SNIC, mainly exchange-version request/response handling and a placeholder link-event worker.
- Important symbols/deps: `snic_ver_enc`, `snic_queue_exch_ver_req`, `snic_io_exch_ver_cmpl_handler`, `snic_get_conf`, and `snic_handle_link`; depends on request allocation/queueing from `snic_io.c`, on-wire structs from `snic_fwint.h`, and firmware-populated capability fields copied into `snic->fwinfo` and `shost`.
- Risks/study notes: `snic_handle_link()` is intentionally unfinished (`SNIC_ASSERT_NOT_IMPL(1)`); version encoding assumes dotted-quad strings and returns `-1` on invalid input; `snic_get_conf()` retries around firmware init races and is a key early-boot handshake.

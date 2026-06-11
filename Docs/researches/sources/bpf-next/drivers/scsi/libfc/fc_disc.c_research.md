# Research: sources/bpf-next/drivers/scsi/libfc/fc_disc.c

Source group: `group-003216-3ea638df0d57`
Grouped report: `Docs/researches/groups/group-003216-3ea638df0d57_research.md`

## `sources/bpf-next/drivers/scsi/libfc/fc_disc.c`
- Purpose: Fibre Channel target discovery layer, including full discovery via Name Server `GPN_FT`, selective rediscovery via RSCN, and remote-port lifecycle coordination.
- Important symbols: `fc_disc_start()`, `fc_disc_restart()`, `fc_disc_gpn_ft_req()` / `_resp()` / `_parse()`, `fc_disc_recv_rscn_req()`, `fc_disc_gpn_id_req()` / `_resp()`, `fc_disc_done()`, and stop helpers.
- Dependencies: libfc local/remote port objects, CT/ELS frame helpers, delayed work, `fc_rport_*` login/logoff/create/destroy APIs, and FC-GS name-service structures.
- Integration role: installs discovery callbacks into `lport->tt`, manages `disc->rports`, and turns directory-service results into `fc_rport_priv` objects marked with a discovery generation (`disc_id`).
- Risks: strict mutex rules are documented up front; parsing handles split CT records across frames via `partial_buf`, which is easy to get wrong; rediscovery can be triggered broadly if any RSCN page uses non-port address formats or if single-port rediscovery errors out.
- Study notes: `disc_id` is advanced to a new odd nonzero generation before a new sweep; `fc_disc_done()` logs in ports found in the latest pass and logs off stale ones; `FC_FS_RJT_UNABL` + `FC_FS_EXP_FTNR` is treated as discovery success, not failure.

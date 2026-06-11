# Research: sources/bpf-next/drivers/s390/scsi/zfcp_fc.c

Source group: `group-003164-557cc8d97ce5`
Grouped report: `Docs/researches/groups/group-003164-557cc8d97ce5_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_fc.c`
- Purpose: handles Fibre Channel control-plane work above raw FSF transport: event posting, generic-services/WKA management, remote-port discovery, ELS processing, ADISC link testing, symbolic-name maintenance, and BSG CT/ELS passthrough.
- Important symbols/configuration: module params `no_auto_port_rescan`, `port_scan_backoff`, and `port_scan_ratelimit` control discovery behavior; `zfcp_fc_port_scan_time()` and `zfcp_fc_port_scan()` implement randomized rate-limited scans.
- Important flow: unsolicited incoming ELS from status-read buffers dispatch through `zfcp_fc_incoming_els()` to PLOGI/LOGO/RSCN handlers; normal discovery uses nameserver `GID_PN` and fabric scan `GPN_FT`; liveness testing uses ADISC via queued `test_link_work`; WKA ports (`ms/ts/ds/as`) are refcounted, opened on demand, and closed after a short delayed idle period.
- Dependencies: relies on `zfcp_ext.h` and `zfcp_fc.h`, plus SCSI FC transport/libfc APIs; sends actual CT/ELS traffic through `zfcp_fsf_send_ct()` and `zfcp_fsf_send_els()`, and feeds failures/successes back into ERP.
- Integration role: connects hardware-reported FC events and name-server lookups to zfcp object creation (`zfcp_port_enqueue()`), port reopen decisions, user-visible fc_transport events, and BSG userspace requests.
- Risks: a lot of async work depends on device refs being acquired/released correctly (`get_device()` around queued work and ADISC completion); `port->d_id` is intentionally zeroed before ADISC completes to force a fresh lookup on later recovery, which makes ordering subtle; GPN_FT scanning can create transient `NOESC` ports then later remove them if they never validate.
- Study notes: this file is best read in three clusters: WKA lifecycle, unsolicited-event handling, and discovery/link-test logic; the BSG path at the end shows how the driver exposes the same CT/ELS plumbing to userspace.

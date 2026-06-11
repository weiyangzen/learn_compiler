# Research: sources/bpf-next/drivers/cdx/controller/cdx_rpmsg.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/controller/cdx_rpmsg.c`
- Purpose: rpmsg transport glue between the CDX controller and firmware-hosted MCDI endpoint `"mcdi_ipc"`.
- Important symbols: rpmsg ID table `cdx_rpmsg_id_table`, transport send helper `cdx_rpmsg_send()`, remoteproc attach/detach helpers, rpmsg callback `cdx_rpmsg_cb()`, deferred controller registration work `cdx_rpmsg_post_probe_work()`, setup/teardown `cdx_setup_rpmsg()` / `cdx_destroy_rpmsg()`.
- Dependencies: rpmsg, remoteproc, OF phandle `"xlnx,rproc"`, MCDI engine `cdx_mcdi_process_cmd()`.
- Integration role: boots/attaches the R5 remote processor, registers the rpmsg driver, creates the rpmsg endpoint, then schedules post-probe registration of the CDX controller with the bus core.
- Risks: `cdx_rpmsg_id_table[0].driver_data` is used as mutable global storage for a controller pointer, which is awkward if multiple controllers ever exist; callback rejects oversize payloads only by length; remoteproc detach uses `rproc_detach()` after a prior `rproc_boot()`, so lifecycle semantics depend on remoteproc API expectations.
- Study notes: the workqueue defers `cdx_register_controller()` out of rpmsg probe context; that separation matters because enumeration can sleep and do significant work.

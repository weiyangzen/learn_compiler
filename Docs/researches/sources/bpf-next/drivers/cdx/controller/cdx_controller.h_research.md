# Research: sources/bpf-next/drivers/cdx/controller/cdx_controller.h

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/controller/cdx_controller.h`
- Purpose: private declarations shared across controller source files.
- Important symbols: rpmsg lifecycle hooks, `cdx_rpmsg_send()`, `cdx_rpmsg_read_resp()` declaration, `cdx_setup_rpmsg()`, `cdx_destroy_rpmsg()`.
- Dependencies: public CDX bus header plus `mcdi_functions.h`.
- Integration role: defines the interface between the platform-controller file and the rpmsg transport file.
- Risks: `cdx_rpmsg_read_resp()` is declared here but not visible in the provided implementation subset; consumers must rely on external definition elsewhere or dead declaration.
- Study notes: header is intentionally narrow; most substantive state lives in `struct cdx_mcdi` from external headers.

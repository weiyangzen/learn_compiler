# Research: sources/bpf-next/drivers/s390/crypto/vfio_ap_debug.h

Source group: `group-003159-267af2e9bdd0`
Grouped report: `Docs/researches/groups/group-003159-267af2e9bdd0_research.md`

## `sources/bpf-next/drivers/s390/crypto/vfio_ap_debug.h`
- Purpose: Small debug wrapper header for the VFIO AP driver.
- Important symbols: Debug levels `DBF_ERR`..`DBF_DEBUG`, `DBF_MAX_SPRINTF_ARGS`, and macros `VFIO_AP_DBF_*` that route to `debug_sprintf_event(vfio_ap_dbf_info, ...)`. Declares global `vfio_ap_dbf_info`.
- Dependencies/configuration: Depends on `<asm/debug.h>` and the s390 debug facility.
- Integration role: Shared by `vfio_ap_drv.c` and `vfio_ap_ops.c` for consistent logging.
- Risks: Macros assume `vfio_ap_dbf_info` is initialized; early callers before `vfio_ap_dbf_info_init()` would be unsafe.
- Study notes: The macros differ slightly: `VFIO_AP_DBF(...)` passes no explicit severity, while the others do.

# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu_ucode_xfer_cz.h

Source group: `group-001594-04e97ddb1075`
Grouped report: `Docs/researches/groups/group-001594-04e97ddb1075_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu_ucode_xfer_cz.h`
Purpose: Carrizo-era SMU microcode transfer/job-list format. It describes how the driver lays out task lists for saving/restoring/loading firmware and registers.

Important symbols/configuration:
- Task/job enums define the mini command language: `TASK_TYPE_*`, `TASK_ARG_*`, `JOB_*`.
- `struct SMU_Task` carries task type, address, size, and linked-list style `next`.
- `struct TOC` contains a fixed `JobList[32]` and a flexible `tasks[]` array.
- `UCODE_ID_*`, masks, and byte sizes enumerate supported microcode blobs.
- Metadata command encodings (`METADATA_CMD_*`) define register patch behaviors and save/load applicability.

Dependencies:
- Pure header-level definitions; depends only on integer types being available through includers.

Integration role:
- Driver code can build a TOC/task graph in memory and hand it to SMU for coordinated ucode/register save/restore flows across suspend/resume or init paths.

Risks:
- Flexible array `tasks[]` requires careful allocation and total-size accounting.
- Hardcoded per-ucode sizes and IDs are firmware/hardware-specific; stale constants would corrupt transfers.
- `END_OF_TASK_LIST` and `IGNORE_JOB` are sentinel values that must not collide with valid indices.

Study notes:
- This is closer to a firmware job descriptor format than a Linux-internal API.
- The metadata mode structs encode different register write/read semantics; mode choice matters for resume correctness.

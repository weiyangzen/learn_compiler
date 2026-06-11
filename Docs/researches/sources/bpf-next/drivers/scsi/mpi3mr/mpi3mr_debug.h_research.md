# Research: sources/bpf-next/drivers/scsi/mpi3mr/mpi3mr_debug.h

Source group: `group-003236-c4e91708a75d`
Grouped report: `Docs/researches/groups/group-003236-c4e91708a75d_research.md`

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi3mr_debug.h`
- Purpose: driver-local logging and dump helpers.
- Important symbols/config: debug bitmasks `MPI3_DEBUG_*` and the `ioc_*` / `dprint_*` macros that gate logging off `ioc->logging_level`. `dprint_dump()` and `dprint_dump_req()` emit raw dword dumps of request/reply buffers.
- Dependencies: expects an `ioc` object with a `name` field and `logging_level`; also uses kernel logging and `le32_to_cpu`.
- Integration role: included via `mpi3mr.h` and used heavily throughout the driver for categorized logging (`INIT`, `RESET`, `BSG`, `CFG`, `TRANSPORT`, etc.). The sysfs `logging_level` attribute in `mpi3mr_app.c` directly controls these masks.
- Risks: “error” macros such as `dprint_bsg_err`, `dprint_cfg_err`, and `dprint_transport_err` still log via `pr_info`, so severity is semantic rather than kernel-log-level-based. More importantly, the include guard ends before `dprint_dump()` and `dprint_dump_req()`, so repeated inclusion in one translation unit would redefine those inline functions.
- Study notes: use this header as the map for interpreting log-level bitmasks and for understanding which code paths are expected to emit traceable diagnostics during bring-up, pass-through, and reset handling.

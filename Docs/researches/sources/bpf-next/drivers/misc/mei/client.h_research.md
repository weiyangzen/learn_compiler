# Research: sources/bpf-next/drivers/misc/mei/client.h

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mei/client.h`
- Purpose: internal MEI client API header exposing client/firmware-client operations plus convenience accessors and logging macros.
- Important symbols/config: inline inspectors like `mei_cl_is_connected`, `mei_cl_mtu`, `mei_cl_is_fixed_address`, `mei_me_cl_uuid/ver/max_conn/...`; declarations for connect/read/write/notify/DMA helpers; log macros `cl_dbg/cl_warn/cl_err`.
- Dependencies: `mei_dev.h` and public `<linux/mei.h>`.
- Integration role: shared contract between MEI core compilation units such as `bus.c`, `client.c`, `debugfs.c`, and transport-specific code.
- Risks: many helpers assume `cl->me_cl` is valid; callers need to honor those preconditions and locking requirements documented in the implementation files.
- Study notes: header exposes both firmware-client list management and host-client runtime APIs, reflecting the tight coupling inside `mei.o`.

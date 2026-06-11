# Research: sources/bpf-next/drivers/s390/cio/cio_debug.h

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/cio_debug.h`
Purpose: common debug event interface for CIO code.

- Important symbols: external debug areas `cio_debug_msg_id`, `cio_debug_trace_id`, `cio_debug_crw_id`; macros `CIO_TRACE_EVENT`, `CIO_MSG_EVENT`, `CIO_CRW_EVENT`; helper `CIO_HEX_EVENT()`.
- Dependencies: `asm/debug.h` infrastructure and externally defined `cio_debugfs_dir`.
- Integration role: lightweight tracing/logging used pervasively across CIO/CSS/CHSC/CHP paths.
- Risks: macros assume debug areas are initialized; no null checks here.
- Study notes: debugfs directory support is declared here but created separately in `cio_debugfs.c`.

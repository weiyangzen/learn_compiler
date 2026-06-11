# Research: sources/bpf-next/fs/nfs/nfs4trace.c

Source group: `group-003613-025797349a18`
Grouped report: `Docs/researches/groups/group-003613-025797349a18_research.md`

## `sources/bpf-next/fs/nfs/nfs4trace.c`
Purpose: instantiates and exports NFSv4 tracepoints declared in `nfs4trace.h`.

Important symbols/configuration:
- `#define CREATE_TRACE_POINTS` before including `nfs4trace.h` causes tracepoint definition emission.
- `EXPORT_TRACEPOINT_SYMBOL_GPL(...)` exports selected pNFS, flexfiles, block layout, and DS connect tracepoints for GPL modules.

Dependencies/integration:
- Includes `nfs4trace.h` plus headers needed by tracepoint prototypes.
- Acts as the concrete compilation unit corresponding to the macro-heavy header.

Risks:
- Essentially none in logic; ABI exposure matters because exported tracepoints become integration hooks for external GPL modules.

Study notes:
- Read together with `nfs4trace.h`; this file is the linker-facing side.

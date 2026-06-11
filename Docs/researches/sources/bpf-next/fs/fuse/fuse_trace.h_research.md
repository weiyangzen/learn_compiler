# Research: sources/bpf-next/fs/fuse/fuse_trace.h

Source group: `group-003586-3d68c729cfc2`
Grouped report: `Docs/researches/groups/group-003586-3d68c729cfc2_research.md`

## `sources/bpf-next/fs/fuse/fuse_trace.h`
- Purpose: tracepoint definitions for observing FUSE request send/completion activity.
- Important symbols/config:
  - `OPCODES` macro table maps FUSE/CFUSE opcodes to printable names and drives both `TRACE_DEFINE_ENUM()` and `__print_symbolic()`.
  - `TRACE_EVENT(fuse_request_send)` records connection dev, request unique ID, opcode, and input length.
  - `TRACE_EVENT(fuse_request_end)` records connection dev, unique ID, output length, and server error code.
- Dependencies:
  - Assumes `struct fuse_req` layout from `fuse_i.h`.
  - Uses Linux tracepoint infrastructure via `<linux/tracepoint.h>` and `trace/define_trace.h`.
- Integration role:
  - Provides stable instrumentation hooks around the FUSE request lifecycle, useful for debugging transport stalls, unexpected opcodes, and server-side errors.
- Risks:
  - Coverage is intentionally narrow: only send/end are traced here, so higher-level cache-state or VFS decisions are not visible from these events alone.
  - Trace fields depend on request headers being already populated correctly.
- Study notes:
  - The opcode table is also a compact summary of protocol surface area negotiated/used elsewhere in these files.

# Research: sources/bpf-next/drivers/s390/cio/ioasm.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/ioasm.c`
- Purpose: thin wrappers around s390 channel-subsystem instructions with tracing and exception-table handling.
- Important symbols: exported `stsch`, `ssch`, `csch`, `chsc`, `hsch`; non-exported wrappers for `msch`, `tsch`, `tpi`, `rsch`, `xsch`, `stcrw`.
- Dependencies: inline assembly, exception tables, tracepoints from `trace.h`, and optional CRW injection via `cio_inject`.
- Integration role: hardware instruction boundary layer used by higher CIO, QDIO, and EADM code.
- Risks: `__ssch()` sets an `exception` flag but returns `CC_TRANSFORM(ccode)` unconditionally, unlike `__stsch()`/`__msch()`; if intentional it is non-obvious, and if accidental it would mask program-check faults. Some wrappers are not exported even though public prototypes exist elsewhere.
- Study notes: every public wrapper emits a corresponding tracepoint, so tracing lives at the exact instruction interface.

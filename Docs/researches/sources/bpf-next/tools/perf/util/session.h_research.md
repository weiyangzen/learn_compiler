# Research: sources/bpf-next/tools/perf/util/session.h

Source group: `group-004560-a6750f57bfd8`
Grouped report: `Docs/researches/groups/group-004560-a6750f57bfd8_research.md`

## `sources/bpf-next/tools/perf/util/session.h`
- Purpose: public/session-internal contract for perf session lifecycle, reader/decompression state, and event-processing APIs.
- Important symbols/config: `struct perf_session` owns `header`, `machines`, `evlist`, `auxtrace`, `ordered_events`, `data`, compression state, and mmap shortcuts (`one_mmap_addr`, `one_mmap_offset`); `struct decomp_data` and `struct decomp` describe decompressed event chains.
- Dependencies: includes `trace-event.h`, `event.h`, `header.h`, `machine.h`, `data.h`, `ordered-events.h`, `util/compress.h`, plus kernel perf ABI headers.
- Integration role: exposes constructors/destructors, event peeking/processing, synthetic event delivery, trace detection, CPU bitmap parsing, endian helpers, and architecture discovery for other perf subsystems.
- Risks: the struct has many mutable ownership-bearing pointers (`evlist`, `data`, `active_decomp`, `auxtrace`), so callers must respect initialization and teardown order from `session.c`; `session_done` is global state affecting long-running processing loops.
- Study notes: the header comments accurately frame the object model as session -> machines -> threads; most behavioral details live in `session.c`, but this file shows the persistent state each processing path relies on.

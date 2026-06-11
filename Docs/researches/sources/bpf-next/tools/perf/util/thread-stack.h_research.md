# Research: sources/bpf-next/tools/perf/util/thread-stack.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/thread-stack.h`
Public interface for thread-stack synthesis and call/return export. It defines the exported `call_return` and `call_return_processor` contracts, flags describing mismatches, and APIs for event ingestion, stack sampling, flushing, and teardown. Integration role is to let record/report code either build synthetic callchains or consume paired call/return intervals; study note: behavior depends heavily on perf sample flag semantics and caller-selected mode (`thread_stack__event()` vs `thread_stack__process()`).

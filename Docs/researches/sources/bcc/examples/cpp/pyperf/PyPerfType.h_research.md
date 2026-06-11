# Research: sources/bcc/examples/cpp/pyperf/PyPerfType.h

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/cpp/pyperf/PyPerfType.h`
- Purpose: shared user-space ABI/types for the pyperf example; mirrors the embedded BPF-side constants and structs.
- Key symbols/config: stack/GIL/thread/pthread enums; fixed-size structs `OffsetConfig`, `PidData`, `Symbol`, `Event`; `PyPerfSample` converts raw perf-buffer `Event` into C++ strings/vector IDs.
- Integration/risk/study notes: this file must stay bitwise aligned with the C string in `PyPerfBPFProgram.cc`; `PyPerfSample` ignores its `rawSize` parameter and trusts `stack_len`, so malformed events could overrun logical expectations if layouts diverge.

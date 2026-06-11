# Research: sources/bcc/src/cc/bcc_exception.h

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/bcc_exception.h`
Defines `StatusTuple`, BCC’s lightweight status/error carrier, plus `TRY2` and typed constructors under `ebpf::error`. It supports legacy integer error codes and newer enum-based codes (`OK`, `UNKNOWN`, `INVALID_ARGUMENT`, `PERMISSION_DENIED`, `SYSTEM`). Integration role is broad: most C++ APIs in this subset return `StatusTuple`. Study note: mixed int/enum code paths preserve backward compatibility but make semantic consistency dependent on caller discipline.

# Research: sources/binutils-gdb/gprofng/common/cc_libcollector.h

Source group: `group-000454-629f58d862d6`
Grouped report: `Docs/researches/groups/group-000454-629f58d862d6_research.md`

## `sources/binutils-gdb/gprofng/common/cc_libcollector.h`
Small shared ABI-facing header for collector-control and `libcollector` code. It defines synchronization-tracing scope flags and process-following policy values that must stay consistent across components.

Important symbols/configuration:
- `SYNCSCOPE_NATIVE` and `SYNCSCOPE_JAVA`: bitmask flags selecting native and Java synchronization tracing.
- `Follow_type` enum:
  - `FOLLOW_NONE = 0x0`
  - `FOLLOW_EXEC = 0x1`
  - `FOLLOW_FORK = 0x2`
  - `FOLLOW_ON = 0x3`
  - `FOLLOW_COMBO = 0x4`
  - `FOLLOW_ALL = 0x7`

Dependencies and integration role:
- Comment states it is shared by “collector control class and libcollector and its modules” and included by `collctrl.h`.
- No external includes; the file is intentionally minimal to keep shared constants stable and easy to consume across C/C++ boundaries.

Risks:
- The enum values appear protocol-like rather than purely local; changing numeric assignments would likely break control/collector interoperability.
- `FOLLOW_ON = 0x3` is the OR of `EXEC` and `FORK`, while `FOLLOW_ALL = 0x7` also includes `FOLLOW_COMBO`; callers may treat these as bitmasks rather than mutually exclusive enum variants.
- Header guard comment says changes should follow a procedure described in `collctrl.h`, which signals compatibility sensitivity.

Study notes:
- Read this as shared configuration vocabulary for process-follow and sync tracing.
- The mixed “enum as bitset” pattern is worth tracking in call sites, because misuse as a plain enum could hide combinational semantics.

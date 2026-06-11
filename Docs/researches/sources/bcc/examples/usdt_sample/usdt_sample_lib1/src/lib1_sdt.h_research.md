# Research: sources/bcc/examples/usdt_sample/usdt_sample_lib1/src/lib1_sdt.h

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/usdt_sample/usdt_sample_lib1/src/lib1_sdt.h`
Purpose: generated SystemTap/DTrace wrapper header declaring semaphores and macros for the SDT probe points. It is not hand-authored logic, but it defines the probe macro ABI used by `lib1.cpp`.

Important symbols/configuration: provides `USDT_SAMPLE_LIB1_SDT_OPERATION_START_SDT_ENABLED()`, `USDT_SAMPLE_LIB1_SDT_OPERATION_START_SDT(...)`, and matching `_END_` forms, backed by `DTRACE_PROBE2`. Semaphore symbols are placed in the `.probes` section.

Dependencies/integration/risk/study notes: generated-file status means it should usually be treated as build output, though this repository includes a checked-in copy. Any changes to the `.d` probe definition file would regenerate this ABI surface.

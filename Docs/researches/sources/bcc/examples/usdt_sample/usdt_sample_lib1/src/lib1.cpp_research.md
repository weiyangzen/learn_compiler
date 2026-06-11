# Research: sources/bcc/examples/usdt_sample/usdt_sample_lib1/src/lib1.cpp

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/usdt_sample/usdt_sample_lib1/src/lib1.cpp`
Purpose: implementation of the sample operation provider, including both FOLLY and SystemTap SDT probe emissions around the logical operation. This is the source the Python USDT scripts are actually targeting.

Important symbols/configuration: `executeAsync()` increments a static atomic `operationIdCounter`, fires `FOLLY_SDT(usdt_sample_lib1, operation_start, ...)` and optionally `USDT_SAMPLE_LIB1_SDT_OPERATION_START_SDT(...)`, sleeps for a randomized latency inside an async task, builds `resp_<input>`, then emits corresponding end probes. Probe names and argument order are the ABI consumed by the tracing scripts.

Dependencies/integration/risk/study notes: depends on FOLLY `StaticTracepoint.h` and the generated `lib1_sdt.h`. Study note: both probe systems are emitted at the same logical points, making this file the clearest reference for how the `_sdt` and non-`_sdt` Python scripts should correlate.

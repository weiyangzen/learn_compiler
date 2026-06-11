# Research: sources/bcc/examples/tracing/urandomread.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/urandomread.py`
Purpose: newer, shorter version of the urandom tracepoint example using `TRACEPOINT_PROBE(random, urandom_read)`. Functionally it is the same demo as the explicit version.

Important symbols/configuration: the BPF program relies on the implicit `args` object provided by `TRACEPOINT_PROBE` and prints `args->got_bits`. The file comment notes kernel support requirements and that this tracepoint was removed after Linux 5.18.

Dependencies/integration/risk/study notes: this is easier to maintain than the explicit struct version, but still tied to a tracepoint that no longer exists on newer kernels. It is best read as historical BCC usage.

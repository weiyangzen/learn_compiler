# Research: sources/binutils-gdb/gold/testsuite/gc_tls_test.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/gc_tls_test.sh`
Purpose: oracle for unused TLS-section collection. `check()` fails if `number` appears in `gc_tls_test.stdout`; integration is a negative symbol-presence test after link inspection. Risk/study: assumes the inspected output names the TLS symbol directly.

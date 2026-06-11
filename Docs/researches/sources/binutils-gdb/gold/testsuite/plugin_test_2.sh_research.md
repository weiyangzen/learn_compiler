# Research: sources/binutils-gdb/gold/testsuite/plugin_test_2.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_2.sh`
Purpose: shared-library variant of the baseline plugin test. It expects a claimed DSO `two_file_shared_2.so` and resolution states like `RESOLVED_DYN` for symbols; integration is to verify plugin resolution reporting against dynamic definitions. Risk/study: distinguishes `PREVAILING_DEF_IRONLY_EXP` from plain IR-only cases.

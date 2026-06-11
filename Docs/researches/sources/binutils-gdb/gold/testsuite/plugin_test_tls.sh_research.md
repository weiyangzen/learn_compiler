# Research: sources/binutils-gdb/gold/testsuite/plugin_test_tls.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_tls.sh`
Purpose: baseline plugin test extended with TLS symbol resolution. It checks standard logs plus `two_file_test_2_tls.o.syms: tls1: PREVAILING_DEF_REG`; integration is to ensure plugin symbol handling covers TLS symbols. Risk/study: otherwise mirrors test 1 closely.

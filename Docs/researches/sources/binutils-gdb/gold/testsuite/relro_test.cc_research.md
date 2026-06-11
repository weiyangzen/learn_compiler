# Research: sources/binutils-gdb/gold/testsuite/relro_test.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/relro_test.cc`
Purpose: comprehensive runtime test for `-z relro`. Important data are non-relro `i1/i2`, relro pointers `p1/p2`, TLS `i3`, weak `using_script`, address-order check `t1()`, SIGSEGV-based write-protection check `t2()`, and signal/terminate handlers; integration is to confirm relro data sits before non-relro data on separate pages and becomes read-only after relocation. Risks/study: intentionally throws from a signal handler, with a terminate fallback acknowledging platform fragility.

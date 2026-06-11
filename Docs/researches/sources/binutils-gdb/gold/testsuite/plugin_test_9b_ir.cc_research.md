# Research: sources/binutils-gdb/gold/testsuite/plugin_test_9b_ir.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_9b_ir.cc`
Purpose: IR-side companion for the previous file. It defines the same class `A`, optionally instantiates it under `USE_CLASS_A`, prints `calling foo`, and calls external `foo()`; integration is likely to test plugin replacement/ODR/type-merging behavior across IR and ELF inputs. Risk/study: behavior changes under `USE_CLASS_A`.

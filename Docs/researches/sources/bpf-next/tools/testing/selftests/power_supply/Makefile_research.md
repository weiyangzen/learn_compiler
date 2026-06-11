# Research: sources/bpf-next/tools/testing/selftests/power_supply/Makefile

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/power_supply/Makefile`
Purpose: declare the power-supply selftest payload. `TEST_PROGS := test_power_supply_properties.sh` and `TEST_FILES := helpers.sh` hand execution and file packaging to the common `../lib.mk` rules. Integration is minimal but important: only the shell entrypoint is a runnable test, while helpers are staged alongside it.

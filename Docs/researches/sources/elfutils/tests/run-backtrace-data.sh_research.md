# Research: sources/elfutils/tests/run-backtrace-data.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-backtrace-data.sh`
Purpose: tests `${abs_builddir}/backtrace-data`, which introspects its own registers/maps and emits backtrace data. Important configuration: unsets `VALGRIND_CMD`, captures stdout/stderr separately, tolerates exit `77`, and then runs `check_unsupported` plus `check_all`. Integration role is validating live-process data collection rather than core-file replay. Risks: environment-sensitive by design and explicitly incompatible with valgrind.

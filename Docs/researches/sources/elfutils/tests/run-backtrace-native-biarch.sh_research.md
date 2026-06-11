# Research: sources/elfutils/tests/run-backtrace-native-biarch.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-backtrace-native-biarch.sh`
Purpose: runs shared native backtrace checks against `backtrace-child-biarch`, gated by `ELFUTILS_DISABLE_BIARCH`. The key symbol is `check_native`, from `backtrace-subr.sh`. Integration role is verifying live unwinding of a biarch test binary. Risk: skips on disabled biarch support and exposes little local detail.

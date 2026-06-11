# Research: sources/binutils-gdb/sim/testsuite/bfin/run-tests.sh

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/run-tests.sh`
- Purpose/integration: local test runner for the Blackfin testsuite, supporting simulator, JTAG, and remote-host execution.
- Key mechanics: parses `-rs/-rj/-rh/-j`, builds `.x`/`.X` binaries with `make`, optionally launches `bfin-gdbproxy`, uploads host binaries via `rcp`, and runs tests in parallel via background jobs; `testit`, `pf`, `dojtag`, and `dorsh` are the main helpers.
- Risks/study notes: script uses Bash-like arrays and `local` while shebanged as `/bin/sh`, so portability depends on a shell with those extensions; result accounting is also process-local inside subshells, so summary counters are not robust across parallel jobs.

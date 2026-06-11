# Research: sources/binutils-gdb/sim/testsuite/bfin/edn_snafu.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/edn_snafu.s`
This looks like a regression for byte scanning under `LSETUP` with an unusual negative loop count setup (`p1 = -1`). The code writes two nonzero words and one zero word to `foo`, then scans bytes until the zero byte is found and verifies the pointer ends 10 bytes from the start. Study note: the loop structure is odd enough that the real target is probably a previous simulator bug around loop termination or byte loads.

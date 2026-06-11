# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-bl-defsym.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-bl-defsym.s`
Call-range fixture using `bl bar` with target placement controlled externally. It covers `CALL26` range handling where the symbol may come from `--defsym` or script placement. Study note: contrasts with `farcall-b-defsym.s` because calls may legally use IP0/IP1-clobbering veneers.

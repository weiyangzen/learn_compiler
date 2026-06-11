# Research: sources/binutils-gdb/gas/testsuite/gas/cris/pic-err-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/pic-err-1.s`
Purpose: negative PIC relocation-size checking under `--pic --no-underscore --emulation=criself`. It mixes `GOTPLT16`, `GOTPLT`, `GOT`, and `GOT16` suffixes with byte/word/dword/register-special destinations to ensure size mismatches error. Study note: some byte-size checks are marked `xfail`, documenting known validation gaps.

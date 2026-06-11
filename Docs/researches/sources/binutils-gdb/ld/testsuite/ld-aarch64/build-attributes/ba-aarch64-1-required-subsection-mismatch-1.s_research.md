# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-required-subsection-mismatch-1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-required-subsection-mismatch-1.s`
Explicit required-subsection mismatch using unusual PAuth values `0xdead`/`0xbeef`. It also keeps BTI/PAC enabled, so the failure target is the required `aeabi_pauthabi` payload. Risk/study: intentionally nonstandard values make diagnosis easy to spot.

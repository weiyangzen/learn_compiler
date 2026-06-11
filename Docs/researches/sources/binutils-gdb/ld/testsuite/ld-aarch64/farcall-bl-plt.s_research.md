# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-bl-plt.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-bl-plt.s`
Call to external `foo` placed out of range of a PLT stub by a large `.skip`. It checks that long-call veneers are emitted for `CALL26` to PLT. Study note: direct companion to `farcall-b-plt.s`.

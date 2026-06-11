# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-pac-plt.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-pac-plt.s`
Entry-point caller with GNU properties included, intended to test PLT generation when BTI/PAC properties are present. Calls external `foo` and `bar`. Integration role is checking that emitted PLT stubs carry compatible landing/authentication behavior. Risk/study: split vs merged property-note includes are both supported.

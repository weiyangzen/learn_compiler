# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-b-plt.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-b-plt.s`
Out-of-range branch to external function `foo` with `.skip` used to force the PLT stub beyond `JUMP26` range. Integration role is ensuring a long-branch veneer is created for jump-to-PLT cases. Risk/study: unlike the global-symbol case, a veneer is expected.

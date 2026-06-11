# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-ie-le-3.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-ie-le-3.s`
IE-to-LE relaxation test using arbitrary registers (`x2`, `x15`) instead of canonical ones. Integration role is ensuring register-choice flexibility in the linker’s matcher. Risk/study: valuable because simplistic optimizers often hardcode register numbers.

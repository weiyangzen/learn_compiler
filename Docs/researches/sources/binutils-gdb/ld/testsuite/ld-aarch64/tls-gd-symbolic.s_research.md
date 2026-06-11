# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-gd-symbolic.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-gd-symbolic.s`
TLS relaxation test under `-Bsymbolic`. It defines `tlsdescvar*`, uses a TLSDESC access for one symbol and GOTTPREL IE access for another, with comments stating no extra relaxation should happen. Integration role is verifying that `-Bsymbolic` changes preemption but not all relaxation opportunities.

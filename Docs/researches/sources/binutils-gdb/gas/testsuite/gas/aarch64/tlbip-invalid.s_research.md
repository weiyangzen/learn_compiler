# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/tlbip-invalid.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tlbip-invalid.s`
Negative `tlbip`/`tlbi` alias test under `.arch armv8-a+d128+xs`, rejecting non-pair-eligible operations and forms that should remain raw `tlbi` only. Study note: useful for understanding which maintenance ops are promotable to pair-register forms.

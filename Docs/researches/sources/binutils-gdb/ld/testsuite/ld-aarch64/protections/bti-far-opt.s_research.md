# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-far-opt.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-far-opt.s`
BTI/PAC far-call optimization fixture. `_start` calls `foo`, `bar`, and `baz`; `foo`/`bar` in a far section call or branch to landing sites containing `bti`, `bti c/j/jc`, `paciasp`, and `pacibsp`. Integration role is ensuring veneers or direct branches choose valid landing pads under control-flow protection. Risk/study: exact target instruction kind is the whole test.

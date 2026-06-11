# Research: sources/binutils-gdb/sim/testsuite/h8300/band.s

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/band.s`
Bit-operation suite covering `band`, `bor`, `bxor`, `bld`, `bst`, `bstz`, and `btst` on registers, indirect memory, and absolute addresses with family-specific availability. Integration role is condition-code-centric bit manipulation semantics; study note: many assertions care only about carry/zero behavior, not register mutation.

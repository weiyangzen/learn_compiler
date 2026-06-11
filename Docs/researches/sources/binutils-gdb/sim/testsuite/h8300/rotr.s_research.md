# Research: sources/binutils-gdb/sim/testsuite/h8300/rotr.s

Source group: `group-000662-dbbe3d1d868d`
Grouped report: `Docs/researches/groups/group-000662-dbbe3d1d868d_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/rotr.s`
This is the rotate-right counterpart to `rotl.s`, and it is even broader on H8SX memory forms: indirect, post/pre increment and decrement, displacement, and absolute addressing are all covered for byte/word/long. The file is valuable for integration because it checks both data results and pointer side effects on address registers while also asserting CCR bits after each rotation. Risks worth noting are a few duplicated `test_gr_a5a5 2` assertions in absolute-mode blocks and the large amount of hand-expanded boilerplate.

# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-2-invalid.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-2-invalid.s`
Negative test for widening multiply-accumulate families like `smlall` plus deliberate misspellings such as `sumlall`. It attacks ZA slice ranges (`0:3` only), bad `vgx` modifiers, wrong source widths, illegal lane indices, malformed tuple starts, and unsupported mnemonic spellings, ensuring the widening integer multiply parser does not over-accept. Study note: the file encodes several hidden invariants at once: allowed ZA segment width, tuple multiplicity, and lane index bounds.

# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_iu.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_iu.s`
- Purpose/integration: Unsigned-integer `dr_a1` coverage, again pairing `A1` math with high-half destination writes. It makes sure unsigned integer multiply/accumulate modes do not borrow signed extraction rules.
- Notables/risks/study notes: The final mixed-mode block is the likely bug magnet because it mixes unsigned integer extraction with `(M)` on the accumulator. Compare this file with `dr_a1_i.s` to isolate signedness-only differences.

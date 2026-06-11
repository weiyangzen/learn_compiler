# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rl_rnd20_m.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rl_rnd20_m.s`
- Purpose/integration: Covers low-half subtract with `(RND20)`, including simple unary/self cases and later mixed dependency blocks. It acts as a regression fence for the alternate rounding mode on low-half subtract operations.
- Notables/risks/study notes: Unlike the RND12 low-half tests, many outputs are intermediate values rather than just saturated endpoints, so this file is useful for reconstructing the exact rounding step. The late interleaved block is especially good for studying operand timing because it writes and rereads multiple registers in one straight-line chain.

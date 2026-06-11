# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512vl-1.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512vl-1.s`
Purpose: feature-gating test around `.arch` transitions for AVX, AVX512F, and AVX512VL. It probes whether `vmovntdq` and `vpternlogq` accept xmm/ymm/zmm forms under each architecture state, integrating with GAS’s per-ISA enablement logic rather than raw encoding correctness. Risk: incorrect architecture inheritance could allow or reject VL-sized forms at the wrong stage.

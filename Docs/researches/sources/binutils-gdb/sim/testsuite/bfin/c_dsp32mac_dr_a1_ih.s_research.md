# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_ih.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_ih.s`
- Purpose/integration: `dr_a1` with integer high-word extraction `(IH)`, writing the extracted result into destination high halves. It focuses on the formatting/extraction step for high-half writeback.
- Notables/risks/study notes: Because the visible destination is only 16 bits wide, errors in sign/zero handling during high-word extraction can be easy to hide; this file’s varied expected highs help expose them. The final mixed-mode block confirms that `(IH)` logic must remain correct even when `A1` uses `(M)` multiplication.

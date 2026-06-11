# Research: sources/bpf-next/drivers/clk/imx/clk-fixup-mux.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-fixup-mux.c`
Purpose: mux subclass with a post-selection fixup hook that can adjust the register write beyond the raw parent index. Core logic is `clk_fixup_mux_set_parent()`.
Dependencies/integration: used for mux registers whose hardware encoding or sideband bits are not representable by the plain common-clock mux helper. It serializes with `imx_ccm_lock`.
Risks/study notes: unlike the generic mux-table helper, it writes the raw `index << shift` before fixup rather than using a value table. Any nontrivial encoding must be fully handled by the callback.

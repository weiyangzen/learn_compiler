# Research: sources/bpf-next/drivers/clk/clk-nomadik.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-nomadik.c`
- Purpose: Nomadik SRC clock controller support, covering global SRC setup, PLL clocks, gated source clocks, HCLK divider, reboot workaround, and debugfs visibility.
- Key symbols: `nomadik_src_init()` maps SRC, configures timer clock source bits, applies optional oscillator-disable DT properties, and registers a reboot notifier; `pll_clk_*` and `src_clk_*` implement the actual clock ops.
- Integration: early `CLK_OF_DECLARE` consumers rely on the global `src_base`; debugfs reports boot/current/requested gate status from SRC registers.
- Risks/study notes: gate enable/disable paths spin until hardware status changes with no timeout; reboot path forcibly enables the main crystal because reboot depends on it.

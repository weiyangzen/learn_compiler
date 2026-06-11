# Research: sources/bpf-next/drivers/clk/clk-gemini.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-gemini.c`
- Purpose: clock and reset controller for Cortina Gemini, with early DT clock bootstrap and later platform-driver registration of leaf clocks/reset controller.
- Key symbols: `gemini_cc_init()` creates the early tree (`xtal`, `vco`, `ahb`, `apb`) and seeds `gemini_clk_data` with `-EPROBE_DEFER`; `gemini_clk_probe()` fills CPU/security/gate/PCI/UART/TVC clocks and registers resets; `gemini_pci_clk_ops` is a custom rate+gate clock.
- Integration: depends on `syscon`/`regmap`, `clk_hw_onecell_data`, reset-controller core, and DT bindings for clock/reset IDs.
- Risks/study notes: `gemini_pci_set_rate()` and `gemini_pci_enable()` use `regmap_update_bits()` with a zero mask in one branch, which looks like a real no-op bug; the comment says security clock derives from APB, but code parents `secdiv` to `"ahb"`; TVC handling explicitly hardcodes 27 MHz despite reading a divider.

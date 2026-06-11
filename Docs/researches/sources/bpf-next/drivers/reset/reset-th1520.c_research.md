# Research: sources/bpf-next/drivers/reset/reset-th1520.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-th1520.c`
- Purpose: T-Head TH1520 reset controller family with multiple compatible strings for distinct register spaces/subsystems, each described by large static reset maps.
- Key symbols: `th1520_reset_map` pairs a bit mask with a register offset; different tables (`th1520_resets`, `_ap_`, `_dsp_`, `_misc_`, `_vi_`, `_vp_`) are selected via OF match data; assert clears bits, deassert sets bits.
- Dependencies/integration: MMIO is wrapped in a regmap; GPU-compatible `"thead,th1520-reset"` has special probe-time initialization that forces GPU reset bits asserted via `TH1520_GPU_RST_CFG_MASK`.
- Risks/study notes: the file is data-heavy and correctness hinges on enum-to-table alignment from `thead,th1520-reset.h`; no status op exists; any sparse enum holes still count toward `nr_resets = ARRAY_SIZE(table)`.

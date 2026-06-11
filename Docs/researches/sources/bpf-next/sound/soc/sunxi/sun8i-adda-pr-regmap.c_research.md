# Research: sources/bpf-next/sound/soc/sunxi/sun8i-adda-pr-regmap.c

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/sunxi/sun8i-adda-pr-regmap.c`
- Purpose: Tiny regmap backend for the analog PRCM audio window used by multiple Allwinner codecs; it abstracts the indirect 5-bit-address/8-bit-data access mechanism.
- Key symbols/config: `adda_reg_read()` and `adda_reg_write()` drive `ADDA_PR_RESET`, `ADDA_PR_WRITE`, address, and data fields via MMIO; `adda_pr_regmap_cfg` exposes `reg_bits = 5`, `val_bits = 8`, `fast_io = true`, `max_register = 31`.
- Integration/risks/study notes: Exported `sun8i_adda_pr_regmap_init()` is the only public entry point and is consumed by the analog codec driver; no explicit polling/acknowledge exists around writes, so correctness relies on the access protocol being synchronous.

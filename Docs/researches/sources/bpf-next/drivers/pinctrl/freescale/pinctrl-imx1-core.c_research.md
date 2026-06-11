# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx1-core.c

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx1-core.c`
Provides the older i.MX1/21/27-specific core, centered on port-based bitfield registers (`MX1_DDIR`, `MX1_OCR`, `MX1_ICONFA/B`, `MX1_GIUS`, `MX1_GPR`, `MX1_PUEN`) rather than the newer i.MX IOMUX scheme. Major logic includes bit/2-bit read-write helpers, DT parsing of `<PIN MUX_ID CONFIG>` tuples, mux decoding macros like `MX1_MUX_FUNCTION/GPIO/DIR/...`, and a custom `pinctrl_desc`; risks are register-layout specificity, mutable static state in `grp_index`, and the older probe flow using `devm_pinctrl_register()` directly instead of register-and-init plus later enable.

# Research: sources/bpf-next/drivers/pinctrl/aspeed/pinmux-aspeed.h

Source group: `group-002994-7daea1f0c1bf`
Grouped report: `Docs/researches/groups/group-002994-7daea1f0c1bf_research.md`

## `sources/bpf-next/drivers/pinctrl/aspeed/pinmux-aspeed.h`
- Core design header for Aspeed’s table-driven mux framework. It documents the problem space in depth and defines the data structures/macros that compress very large SoC pinmux tables into declarative entries.
- Important runtime types are `struct aspeed_sig_desc` (one register predicate), `struct aspeed_sig_expr` (AND of descriptors for one signal/function on one pin), `struct aspeed_pin_desc` (priority-ordered lists of signal-expression lists for a pin), `struct aspeed_pin_group`, `struct aspeed_pin_function`, `struct aspeed_pinmux_ops`, and `struct aspeed_pinmux_data`.
- The macro layer is the main feature: `SIG_DESC_*`, `SIG_EXPR_*`, `PIN_DECL_*`, `GROUP_DECL`, `FUNC_DECL_*`, `FUNC_GROUP_DECL`, `SSSF_PIN_DECL`, etc. These macros create descriptors, expressions, expression lists, pin priority tables, group pin arrays, and function-to-group arrays with compile-time symbol naming intended to catch copy/paste mistakes.
- The header hardcodes supported mux IP indices (`ASPEED_IP_SCU`, `ASPEED_IP_GFX`, `ASPEED_IP_LPC`) and defines `ASPEED_NR_PINMUX_IPS`, which sizes the regmap array in `aspeed_pinmux_data`.
- Integration role: SoC files are expected to be almost entirely macro invocations from this header; the generic runtime later consumes the generated arrays through `drv_data` pointers in `struct pinctrl_pin_desc`.
- Risks and study notes: GPIO detection elsewhere depends on the naming rules documented here: GPIO signal names must begin with `"GPI"` and pin-specific GPIO functions must use the same name as the signal. The macro system is powerful but opaque; when studying a pin, it helps to mentally expand one `PIN_DECL_n` into its generated expression lists and priority arrays.

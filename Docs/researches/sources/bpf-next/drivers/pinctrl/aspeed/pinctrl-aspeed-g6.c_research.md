# Research: sources/bpf-next/drivers/pinctrl/aspeed/pinctrl-aspeed-g6.c

Source group: `group-002994-7daea1f0c1bf`
Grouped report: `Docs/researches/groups/group-002994-7daea1f0c1bf_research.md`

## `sources/bpf-next/drivers/pinctrl/aspeed/pinctrl-aspeed-g6.c`
- AST2600/“G6” SoC-specific pinctrl definition file. It is mostly a data table describing 258 pins, their muxable signals, pin groups, functions, and per-pin pinconf wiring, then binds that table into a platform driver for `aspeed,ast2600-pinctrl`.
- Important symbols are the SCU register offsets (`SCU400`, `SCU500`, `SCU610`, etc.), `ASPEED_G6_NR_PINS`, the large macro-generated pin/group/function declarations, `aspeed_g6_pins`, `aspeed_g6_groups`, `aspeed_g6_functions`, `aspeed_g6_configs`, and `aspeed_g6_pin_config_map`.
- The mux model is expression-based: each signal/function combination is described by one or more `aspeed_sig_desc` register predicates, with priority-ordered pin declarations like `PIN_DECL_2/3/4`. This supports cases such as RGMII vs RMII selection gated by strap bits (`SCU500`/`SCU510`), multi-group functions (`FUNC_DECL_2/3`), and alternate GPIO/pass-through arrangements.
- `aspeed_g6_sig_expr_set()` is the SoC-specific write path. It applies each descriptor with `regmap_update_bits()`, special-cases hardware strap registers (`SCU500`/`SCU510`) because they are write-1-clear paired with `SCU504`/`SCU514`, then re-evaluates the expression and returns `-EPERM` if the requested state still does not hold.
- Integration role: this file depends on the generic Aspeed mux/pinctrl engine in `pinctrl-aspeed.c` and `pinmux-aspeed.c`, plus the macro layer in `pinmux-aspeed.h`. Probe fills in pin numbers sequentially before calling `aspeed_pinctrl_probe()`. The exported Linux pinctrl ops are standard wrappers around generic Aspeed helpers.
- Risks and study notes: there is an explicit `FIXME` around the `AF25`/`AE26` I3C3/FSI1 pin definitions, so those priorities/bits are known uncertain. Strap mutation is delicate and platform-policy-sensitive. The file relies heavily on macro aliasing and alphabetical table consistency, so edits are easy to get subtly wrong even if they compile. The ops variable is named `aspeed_g5_ops` despite being used by G6; likely harmless, but confusing during code reading.

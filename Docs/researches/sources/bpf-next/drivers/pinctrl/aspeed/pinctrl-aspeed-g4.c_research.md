# Research: sources/bpf-next/drivers/pinctrl/aspeed/pinctrl-aspeed-g4.c

Source group: `group-002993-0ce3cd8aa5a0`
Grouped report: `Docs/researches/groups/group-002993-0ce3cd8aa5a0_research.md`

## `sources/bpf-next/drivers/pinctrl/aspeed/pinctrl-aspeed-g4.c`

Purpose: AST2400/“G4” pinctrl driver data plus minimal SoC-specific mux logic. The file mostly declares the SoC pin database: pin IDs, alternate-signal expressions, function groups, exported functions, and generic pinconf mappings, then wires that data into the common Aspeed pinctrl core.

Important symbols/configuration:
- Register-offset macros `SCU80`..`SCUAC`, `HW_STRAP1/2`, `SCU3C`, `SCU48` mirror datasheet names so signal tables can be transcribed directly.
- Pin/function description is macro-driven:
  - `SSSF_PIN_DECL`, `PIN_DECL_*` define per-pin muxable signals.
  - `SIG_EXPR_DECL_*` and `SIG_EXPR_LIST_DECL_*` encode enable/disable conditions, including multi-register conditions and strap-dependent modes.
  - `FUNC_GROUP_DECL` builds Linux-visible pin groups/functions.
- Large functional clusters are visible in the tables: `SD1/SD2`, `I2C3-14`, `RMII1/2`, `RGMII1/2`, `ROM8/ROM16`, `SPI1`/`SPI1DEBUG`/`SPI1PASSTHRU`, `VPI18/24/30`, `VPO12/24`, ACPI/SIO, UARTs, ADC, USB, GPIO passthrough.
- `ASPEED_G4_NR_PINS` is `224`; note the comment that logical pin count includes invalid/non-GPIO positions to preserve numbering.
- `aspeed_g4_configs[]` maps generic pinconf properties to SCU bits for pull-downs, drive strength, ADC pull-downs, and GPIO D/E passthrough debounce.
- `aspeed_g4_pin_config_map[]` translates Linux generic pinconf values to bit encodings.
- `aspeed_g4_sig_expr_set()` is the only substantive runtime logic. It applies each descriptor with `regmap_update_bits()`, skips most hardware strap writes, reevaluates the expression with `aspeed_sig_expr_eval()`, and returns `-EPERM` if the requested mux state cannot actually be realized.

Dependencies:
- Linux pinctrl/pinmux/pinconf frameworks and platform driver model.
- Aspeed shared helpers from `pinctrl-aspeed.h`, `pinmux-aspeed.h`, and common core sources via callbacks such as `aspeed_pinmux_set_mux`, `aspeed_gpio_request_enable`, `aspeed_pinctrl_probe`, `aspeed_pin_config_*`.
- `regmap`-backed register access is assumed through the common probe path.

Integration role:
- Supplies AST2400-specific static data to the generic Aspeed pinctrl engine through `aspeed_g4_pinctrl_data`, `aspeed_g4_pinctrl_desc`, and `aspeed_g4_ops`.
- Registers as `aspeed-g4-pinctrl` and matches `aspeed,ast2400-pinctrl` plus deprecated `aspeed,g4-pinctrl`.
- `probe()` renumbers the alphabetically sorted `aspeed_g4_pins[]` array to contiguous Linux pin numbers before delegating to the common probe.

Risks:
- The file is heavily table-driven; a single wrong bit/mask/group membership can silently misroute hardware functions.
- Strap registers are treated mostly read-only; requested mux changes may remain impossible on boards whose boot straps disagree.
- GPIO passthrough debounce is only partially supported because timing lives in the GPIO block while mux ownership lives here.
- Pin list ordering matters: comments say arrays are alphabetically sorted, while earlier numeric defines follow GPIO-bank order. Renumbering in `probe()` hides this, but any mismatch between tables can be subtle.

Study notes:
- Read this as a declarative hardware map, not as algorithmic code.
- The most important runtime path is: group/function selection -> common Aspeed mux code -> `aspeed_g4_sig_expr_set()` -> descriptor writes/evaluation.
- Good anchors for understanding the schema are one simple pin (`D6`/`MAC1LINK`), one dual-mode pin (`E18` EXTRST vs `SPICS1`), one strap-gated bus (`ROM16`/`ROM16S`), and one large aggregate function (`VPI24` or `ROM8`).

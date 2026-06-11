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

## `sources/bpf-next/drivers/pinctrl/aspeed/pinctrl-aspeed-g5.c`

Purpose: AST2500/“G5” successor to the G4 driver. It retains the same table-driven pin database structure, but adds support for mux conditions involving extra IP blocks beyond the SCU, notably graphics (`ASPEED_IP_GFX`) and LPC (`ASPEED_IP_LPC`), plus some AST2500-specific strap semantics.

Important symbols/configuration:
- Same register naming pattern as G4, plus:
  - `LHCR0` for LPC host-control register access.
  - `GFX064` for graphics/DVO-related mux control.
  - `COND1`/`COND2` reusable descriptor predicates that gate many pin functions.
- Static pin database covers AST2500-specific capabilities such as `LPCHC`, `LPCPLUS`, `ESPI`, `SPI2*`, `PNOR`, `VPO`, DASH-related overlays, and a simplified `VPI24` model.
- `ASPEED_G5_NR_PINS` is `236`.
- `aspeed_g5_configs[]` extends the same generic pinconf handling model across AST2500 bank layout and RGMII/ADC/debounce controls.
- `aspeed_g5_acquire_regmap()` lazily resolves non-SCU regmaps from DT property `aspeed,external-nodes`:
  - index `0` for GFX syscon,
  - index `1` for LPC, with explicit parent compatibility check `aspeed,ast2500-lpc-v2`.
- `aspeed_g5_sig_expr_eval()` overrides generic evaluation so descriptors can span SCU/GFX/LPC regmaps.
- `aspeed_g5_sig_expr_set()` mirrors G4 behavior but adds AST2500-specific strap handling: set bits in `HW_STRAP1` are cleared via writes to `HW_REVISION_ID` (`SCU7C`) before `regmap_update_bits()`.

Dependencies:
- Same Linux pinctrl/platform infrastructure as G4.
- Extra kernel dependencies: `syscon`, `of.h`, and regmap lookups from phandles for external IP blocks.
- Shared Aspeed core callbacks remain the integration backbone (`aspeed_pinctrl_probe`, `aspeed_pinmux_set_mux`, `aspeed_pin_config_*`, etc.).

Integration role:
- Acts as the AST2500-specific data/control layer for the shared Aspeed pinctrl core.
- `probe()` both renumbers pins and stores `&pdev->dev` into `aspeed_g5_pinctrl_data.pinmux.dev`, which is required because dynamic regmap acquisition and error logging use the device pointer.
- Registered as `aspeed-g5-pinctrl`; matches `aspeed,ast2500-pinctrl` and deprecated `aspeed,g5-pinctrl`.

Risks:
- DT integration is stricter than G4: missing or misordered `aspeed,external-nodes` phandles breaks GFX/LPC-backed mux expressions.
- AST2500 strap mutation is more delicate; the special `SCU70`/`SCU7C` behavior means incorrect descriptor masks could clobber strap state.
- Conditional muxing is more complex because many signals depend on both pinctrl registers and external-IP mode bits (`CRT_DVO_*`, `PNOR_DESC`, `ESPI_DESC`, etc.).
- As with G4, the table-driven style makes review difficult; group completeness and alias correctness are easy to get wrong.

Study notes:
- Compared with G4, the main conceptual change is cross-IP mux evaluation, not the pin table syntax itself.
- The critical runtime path is: common mux request -> `aspeed_g5_sig_expr_set()` -> `aspeed_g5_acquire_regmap()` -> per-descriptor writes/evaluation across SCU/GFX/LPC.
- Useful examples for tracing complexity:
  - `LPCHC`/`LPCPLUS` pins show non-SCU descriptor usage.
  - `VPO*` pins demonstrate GFX `CRT_DVO_EN_DESC` coupling.
  - `ESPI` pins show AST2500-only host-interface multiplexing.
- If studying differences vs G4, focus on `aspeed_g5_acquire_regmap()`, `aspeed_g5_sig_expr_eval()`, and the new function families (`ESPI`, `PNOR`, `SPI2`, `LPCHC`).

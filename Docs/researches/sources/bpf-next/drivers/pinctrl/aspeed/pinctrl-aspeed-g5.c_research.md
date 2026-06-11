# Research: sources/bpf-next/drivers/pinctrl/aspeed/pinctrl-aspeed-g5.c

Source group: `group-002993-0ce3cd8aa5a0`
Grouped report: `Docs/researches/groups/group-002993-0ce3cd8aa5a0_research.md`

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

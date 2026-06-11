# Research: sources/bpf-next/drivers/pinctrl/aspeed/pinmux-aspeed.c

Source group: `group-002994-7daea1f0c1bf`
Grouped report: `Docs/researches/groups/group-002994-7daea1f0c1bf_research.md`

## `sources/bpf-next/drivers/pinctrl/aspeed/pinmux-aspeed.c`
- Minimal evaluation engine for the Aspeed mux-expression model. This file does not choose functions; it only evaluates whether descriptor/expressions currently match enabled or disabled states.
- `aspeed_sig_desc_eval()` reads one register field through regmap, logs the expected and actual value, and returns `1/0/<0>` for match/mismatch/error. It uses the descriptor’s `mask`, `enable`, and `disable` encodings rather than assuming single-bit toggles.
- `aspeed_sig_expr_eval()` evaluates an entire signal expression by ANDing all of its descriptors. If the SoC provided a custom `.eval` op, that overrides the generic behavior.
- `aspeed_pinmux_ips[]` exists only for readable debug messages (`SCU`, `GFX`, `LPC`).
- Integration role: `pinctrl-aspeed.c` uses these helpers to decide whether a mux path is already active, whether a higher-priority signal must be disabled, and whether a write succeeded. SoC-specific setters like `aspeed_g6_sig_expr_set()` call back into `aspeed_sig_expr_eval()` for post-write verification.
- Risks and study notes: the tri-state return convention matters. `0` means “expression is in neither desired state nor hard error,” which is different from failure and is used by higher layers to decide whether to write. Multi-bit fields are first-class here; that is why the code never reduces mux state to simple set/clear logic.

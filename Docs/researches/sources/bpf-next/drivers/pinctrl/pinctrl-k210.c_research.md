# Research: sources/bpf-next/drivers/pinctrl/pinctrl-k210.c

Source group: `group-003019-b02bb18d911c`
Grouped report: `Docs/researches/groups/group-003019-b02bb18d911c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-k210.c`
- Purpose: pinctrl/FPIOA driver for Canaan K210, where almost any function can be routed to any of 48 pins; it also exposes 8 pseudo-groups for IO power domains.
- Important symbols/config:
  - `struct k210_fpioa` mirrors the MMIO layout: `pins[48]`, `tie_en[8]`, `tie_val[8]`.
  - Bit definitions (`K210_PC_*`) describe one pin’s full mode word: drive, OE/IE polarity, pull-up/down, slew, Schmitt, input inversion, etc.
  - `k210_pcf_infos[]` is the function catalog. Each function has a default electrical mode via `mode_id`, converted through `k210_pinconf_mode_id_to_mode[]`.
  - Custom pinconf params extend generic pinconf with `PIN_CONFIG_OUTPUT_INVERT` and `PIN_CONFIG_INPUT_INVERT`.
  - DT `pinmux` cells are parsed with `K210_PG_FUNC` and `K210_PG_PIN` from `dt-bindings/pinctrl/k210-fpioa.h`.
- Dependencies/integration:
  - Uses Linux pinctrl core, generic DT config parsing, `pinctrl-utils`, `syscon` regmap for power-domain voltage selection, and two clocks (`ref`, optional `pclk`).
  - `k210_fpioa_probe()` maps MMIO, enables clocks, resolves the sysctl power regmap/phandle, initializes tied inputs, then registers the pinctrl device.
- Core behavior:
  - Pinmux is fully crossbar-like: `k210_pinmux_get_function_groups()` returns all 48 pin groups for every function; `k210_pinmux_set_mux()` just writes the function+default mode into the selected pin register.
  - Pinconf works by read/modify/write of the same per-pin register in `k210_pinconf_set_param()`.
  - Group configs are special-cased: selectors `48..55` are voltage-domain groups and only accept `PIN_CONFIG_POWER_SOURCE`.
  - `k210_fpioa_init_ties()` pre-enables tie-high inputs for functions whose default mode is `IN_TIE`.
- Risks / notable visible issues:
  - `#define K210_PC_BIAS_MASK (K210_PC_PU & K210_PC_PD)` uses `&`, yielding `0`; `PIN_CONFIG_BIAS_DISABLE` therefore clears nothing. This looks like a real bug and likely should be `|`.
  - `PIN_CONFIG_BIAS_PULL_UP` / `PULL_DOWN` set one bit but do not clear the opposite bias bit, so repeated reconfiguration can leave both asserted unless hardware defines that safely.
  - `k210_pinctrl_dt_subnode_to_map()` indexes `k210_pcf_infos[func]` without an explicit bounds check on `func` from DT.
- Study notes:
  - This driver is much less table-heavy than Ingenic: the essential model is “function ID + electrical mode in one 32-bit pin register.”
  - The fake power-domain groups are an important design quirk; they are not muxable pins, only pinconf targets.

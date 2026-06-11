# Research: sources/bpf-next/drivers/phy/microchip/sparx5_serdes.c

Source group: `group-002978-c11dc3c4005e`
Grouped report: `Docs/researches/groups/group-002978-c11dc3c4005e_research.md`

## `sources/bpf-next/drivers/phy/microchip/sparx5_serdes.c`
Purpose: full SerDes provider for Microchip Sparx5 and LAN969x switch families. It supports 6G, 10G, and 25G lanes; mode/media/speed changes; CMU configuration; and per-family IO maps.

Important symbols/configuration:
- Static preset tables (`media_presets_25g`, `mode_presets_25g`, `media_presets_10g`, `mode_presets_10g`) encode analog tuning and link-mode recipes.
- `sparx5_serdes_match_data` instances (`sparx5_desc`, `lan969x_desc`) define family-specific IO maps, target sizes, counts, and callbacks for SerDes type and CMU lookup.
- `sparx5_sd25g28_get_params()` and `sparx5_sd10g28_get_params()` translate high-level mode/media/arg choices into large parameter structs.
- `sparx5_sd25g28_apply_params()` and `sparx5_sd10g28_apply_params()` are the core hardware sequencers, writing extensive register sets and validating PLL/PMA reset state.
- `sparx5_cmu_cfg()` / `sparx5_cmu_apply_cfg()` manage CMU bring-up and lock checks.
- Runtime entry points are `sparx5_serdes_set_mode`, `set_speed`, `set_media`, `reset`, `power_on`, `power_off`, and `validate`.

Dependencies:
- Generic PHY framework, a single core clock, one large MMIO region subdivided by family-specific IO maps, and the helper/register APIs from `sparx5_serdes.h` plus its included regs header.
- DT matching selects either `"microchip,sparx5-serdes"` or `"microchip,lan9691-serdes"`.

Integration role:
- This is the central switch-SerDes provider for two related ASIC families. Consumers request PHYs by SerDes index; the driver then configures lane type, CMU source, speed/media tuning, and power state.

Risks:
- Extremely stateful and hardware-specific; many defaults are implicit in preset tables and raw constants.
- Global `const unsigned int *tsize;` is assigned at probe from match data, which is notable shared mutable global state if multiple instances/families ever coexist.
- Configuration is re-applied on speed/media/mode changes; callers must set a coherent combination or `validate()`/runtime checks may reject it.
- Reset paths reuse the same config functions with flags, so partial failures can leave hardware mid-sequence.

Study notes:
- Best reading order: probe/match-data, SerDes type classification, mode mapping (`sparx5_serdes_get_serdesmode`), then one apply path (`sd10g28` or `sd25g28`).
- The preset/params separation is key: tables encode policy, `*_apply_params()` encodes register-level execution.

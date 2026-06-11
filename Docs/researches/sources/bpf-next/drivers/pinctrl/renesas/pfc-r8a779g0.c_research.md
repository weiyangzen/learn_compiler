# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a779g0.c

Source group: `group-003051-9fc81edb9e80`
Grouped report: `Docs/researches/groups/group-003051-9fc81edb9e80_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a779g0.c`

Purpose: Much larger SoC-specific PFC definition for `r8a779g0`, covering many more GPIO banks and peripheral alternatives than `r8a779f0`, including AVB/TSN Ethernet, CAN-FD, PWM, TPU, SSI, multiple SCIF/HSCIF/MSIOF instances, QSPI/RPC, MMC, and I2C.

Important symbols/configuration:
- `CPU_ALL_GP` spans banks `0..8` with mixed `PORT_GP_CFG_*` and `PORT_GP_CFG_1(...)` calls; it marks which banks support dual-voltage operation versus plain drive/bias only.
- `CPU_ALL_NOGP` introduces non-GPIO voltage-control pins `VDDQ_AVB0/1/2` and `VDDQ_TSN0`, unlike `r8a779f0`.
- `GPSR0..GPSR8`, `IP0SR0..IP1SR8`, and `MOD_SEL8_*` define a dense mux space. `MOD_SEL8` is dedicated to switching I2C pins (`SCLx/SDAx`) between direct I2C mode and alternate serial/GPIO functions.
- `pinmux_data[]` is the exhaustive mux map. Most entries use `PINMUX_IPSR_GPSR`, while I2C-capable pads use `PINMUX_IPSR_MSEL` to bind mux choice to `SEL_SCLx_*` / `SEL_SDAx_*`.
- Peripheral grouping is extensive: AVB0/1/2 each have link/magic/phy/mdio/rgmii/AVTP groups; TSN0 has similar breakdown; HSCIF1/3 and SCIF1/3 have `_a`/`_b` alternative pinouts; CANFD5 and PWM1/PWM3 likewise have multiple placements.

Dependencies:
- Same shared Renesas sh-pfc framework dependency as above, but the file stresses more advanced helpers/macros: `PINMUX_NOGP_ALL`, `PINMUX_IPSR_MSEL`, range-based `PINMUX_CFG_REG_VAR`, and many `BUS_DATA_PIN_GROUP(...)` expansions.
- Linux dependency remains minimal and structural.

Integration role:
- Exports `const struct sh_pfc_soc_info r8a779g0_pinmux_info` for the common driver.
- `r8a779g0_pin_to_pocctrl()` is more complex: it routes GPIO bank ranges and dedicated `PIN_VDDQ_*` pads to different POC registers (`POC0/1/3/4/5/6/7/8`), so pin voltage programming is spread across several domains.

Risks:
- High collision surface: many pads are shared among SCIF/HSCIF, MSIOF, IRQ, PWM, TPU, and I2C selections; configuration mistakes can be valid syntactically but electrically wrong.
- I2C pins 0-5 are mode-selected through `MOD_SEL8`; alternate serial functions on the same pads depend on choosing the non-I2C selector values consistently.
- Alternative routing variants (`_a`, `_b`) for the same peripheral mean board DTS authors must pick mutually compatible groups; the file does not enforce exclusivity beyond shared pins.
- Bias/drive comments occasionally describe the logical default function on a pad, not every alternate function, so register tuning reviews need to follow the pin number rather than the comment label alone.
- `r8a779g0_pin_to_pocctrl()` only covers specific banks and dedicated VDDQ pins; unsupported pins return `-EINVAL`, which matters for generic voltage-control paths.

Study notes:
- Compared with `r8a779f0`, this file uses substantially more banks, more register blocks (`GPSR0..8`, `IPSR0..8` families), and dedicated non-GPIO voltage pins, reflecting a more partitioned pad/voltage architecture.
- AVB0/1/2 and TSN0 are modeled as separate Ethernet-class fabrics, each with explicit AVTP timing pins; this is useful when tracing board designs with multiple MACs.
- The file follows the same sh-pfc construction pattern as other Renesas PFC descriptions: macro-declared mux enums, `pinmux_data[]`, grouped pin arrays, function name arrays, MMIO register descriptors, then final `sh_pfc_soc_info`.

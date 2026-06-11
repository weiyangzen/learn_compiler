# Research: sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-gpio.c

Source group: `group-004371-27ea7cf99c5b`
Grouped report: `Docs/researches/groups/group-004371-27ea7cf99c5b_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-gpio.c`
- Provides pinctrl-based pad mux switching for audio pins: ADDA data lanes, multiple I2S ports, VOW, TDM, and clock/data variants.
- Important symbols: global `aud_gpios[]` maps logical audio GPIO states to DT pinctrl state names; `mt8192_afe_gpio_init()` resolves them; `mt8192_afe_gpio_request()` is the public DAI-oriented switchboard.
- Dependencies: Linux pinctrl consumer API, `mt8192-afe-common.h` DAI IDs, and the exported header.
- Integration role: DAPM event handlers in ADDA/I2S/TDM call `mt8192_afe_gpio_request()` to assert or deassert pinmux state as streams power up or down.
- Risks: `aud_pinctrl` and `aud_gpios` are global statics, so the code assumes a single device instance; most request paths ignore `mt8192_afe_gpio_select()` return values and still return success; initialization quietly leaves unresolved states unprepared.
- Study note: `mt8192_afe_gpio_init()` forces `CLK_MOSI` on and explicitly initializes ADDA GPIOs to the disabled state.

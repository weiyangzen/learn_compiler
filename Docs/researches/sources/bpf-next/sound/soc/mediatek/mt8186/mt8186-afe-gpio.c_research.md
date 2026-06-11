# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-gpio.c

Source group: `group-004366-e0cf0edb20ba`
Grouped report: `Docs/researches/groups/group-004366-e0cf0edb20ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-gpio.c`
- Purpose: pinctrl-based pad-state management for audio interfaces.
- Important symbols: `enum mt8186_afe_gpio`, `aud_gpios[]` naming the DT pinctrl states, `mt8186_afe_gpio_init()`, and `mt8186_afe_gpio_request()` dispatching by DAI/uplink direction.
- Dependencies: Linux pinctrl consumer API, DAI IDs from `mt8186-afe-common.h`, and serialized access through `gpio_request_mutex`.
- Integration role: DAPM event handlers in DAI code call this to switch MOSI/MISO, I2S, TDM, and PCM pins on demand.
- Risks: `aud_pinctrl` and `aud_gpios[]` are file-global, so the implementation assumes a single relevant device instance; missing pin states are only debug-logged during init, which keeps boot tolerant but can defer failures until path activation.
- Study notes: ADDA is special-cased into separate UL/DL helpers because its clock/data pins are split by direction; all other DAIs map directly to ON/OFF pinctrl states.

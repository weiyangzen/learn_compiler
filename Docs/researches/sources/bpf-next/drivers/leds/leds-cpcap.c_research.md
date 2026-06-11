# Research: sources/bpf-next/drivers/leds/leds-cpcap.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-cpcap.c`
Purpose: Motorola CPCAP PMIC LED driver exposing several single-color LEDs plus special-purpose LEDs (`adl`, `cp`) through `led_classdev`. Key symbols are `struct cpcap_led_info` for per-LED register/mask/init metadata, `cpcap_led_val()` for packing current-limit and duty-cycle fields, and `cpcap_led_set()` which sequences regulator power and register writes. Dependencies are the parent CPCAP `regmap`, a `vdd` regulator, OF match data, and the LED core. Integration role: a platform child driver that relies on DT `compatible` and `label`; risks include hardcoded hardware workarounds (`CPCAP_LED_NO_CURRENT` before off), unsupported-device detection via `reg == 0`, and no explicit cleanup path because it is fully devm-managed.

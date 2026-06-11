# Research: sources/bpf-next/include/linux/mfd/wm8350/pmic.h

Source group: `group-003782-607965c07fc6`
Grouped report: `Docs/researches/groups/group-003782-607965c07fc6_research.md`

## `sources/bpf-next/include/linux/mfd/wm8350/pmic.h`
- Purpose: WM8350 PMIC/regulator/current-sink register map plus helper APIs and platform-facing state for regulators and LED/current-sink integration.
- Important symbols: regulator/current-sink register IDs, bitfields for DCDC/LDO/limit-switch/current-sink control, regulator numbering constants (`WM8350_DCDC_*`, `WM8350_LDO_*`, `WM8350_ISINK_*`), hibernate mode constants, regulator IRQ IDs, and APIs such as `wm8350_register_regulator()`, `wm8350_register_led()`, `wm8350_dcdc_set_slot()`, `wm8350_ldo_set_slot()`, `wm8350_isink_set_flash()`.
- Important configuration: covers requested/active/sleep regulator state, startup/shutdown slot timing, UV error action, hibernate behavior, voltage select, force-PWM controls, current-sink flash timing, and LED helper structs that bind an ISINK and DCDC regulator pair to `led_classdev`.
- Dependencies/integration: includes `<linux/platform_device.h>`, `<linux/leds.h>`, and `<linux/regulator/machine.h>`; `struct wm8350_pmic` is embedded into `struct wm8350` by `core.h`.
- Risks: this header mixes several abstraction layers: raw register fields, regulator IDs, LED composition, and helper APIs. Many constants are pre-shifted policy values, so combining them incorrectly with raw masks is easy. `NUM_WM8350_REGULATORS` fixes array sizes and couples code to the visible device variant.
- Study notes: DCDC2/5 are modeled differently from DCDC1/3/4/6 because they expose mode/feedback/ILIM fields directly. The LED path is built on regulators rather than a separate LED engine, which is useful context when tracing current-sink users.

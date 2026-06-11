# Research: sources/bpf-next/drivers/leds/leds-lm3533.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-lm3533.c`
Purpose: platform child driver for LM3533 control banks with brightness, hardware blink/pattern control, and numerous sysfs attributes for ALS, PWM, mapping, and rise/fall timing. Key symbols are `struct lm3533_led`, `lm3533_led_pattern_enable()`, the delay quantization helpers (`lm3533_led_get_hw_delay()` etc.), and attribute handlers backed by parent LM3533 register helpers. Dependencies are the LM3533 MFD core (`lm3533_*` helpers), platform data per child, and LED class sysfs groups. Integration role: one platform device per control bank, exposing both basic LED control and low-level tuning knobs; risks include heavy reliance on external parent helpers, many mutable sysfs controls with little policy, and hardware-specific delay quantization surprising callers.

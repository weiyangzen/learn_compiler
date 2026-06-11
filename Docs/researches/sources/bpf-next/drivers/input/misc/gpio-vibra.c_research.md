# Research: sources/bpf-next/drivers/input/misc/gpio-vibra.c

Source group: `group-002022-9091d7452fe9`
Grouped report: `Docs/researches/groups/group-002022-9091d7452fe9_research.md`

## `sources/bpf-next/drivers/input/misc/gpio-vibra.c`
- Purpose/flow: GPIO-backed vibrator driver exposing memless `FF_RUMBLE`; play requests are reduced to on/off and serviced in a workqueue that enables a regulator and asserts the enable GPIO.
- Key symbols/config/deps/study: `struct gpio_vibrator`, `gpio_vibrator_start()/stop()`, mandatory `"vcc"` regulator plus `"enable"` GPIO, and PM ops that stop/restart the motor based on cached `running`; it depends on platform properties, gpiod, regulator, and input FF. Risk/study note: magnitude is discarded after nonzero detection, so this is a binary vibrator backend.

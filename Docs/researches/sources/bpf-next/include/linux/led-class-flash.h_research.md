# Research: sources/bpf-next/include/linux/led-class-flash.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/led-class-flash.h`
Defines the flash LED class on top of the generic LED class: fault bit definitions, `struct led_flash_ops`, per-setting range/value container `struct led_flash_setting`, `struct led_classdev_flash`, registration APIs, and helpers for strobe/brightness/timeout/duration. It depends directly on `linux/leds.h`.

Integration role is the kernel-facing API for camera flash/torch drivers and V4L2-aligned fault reporting. Risks are incomplete op tables (`strobe_get` optional, others effectively required by helpers) and keeping fault bits synchronized with V4L2, as the comment explicitly requires.

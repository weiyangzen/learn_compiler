# Research: sources/bpf-next/include/linux/leds-pca9532.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/leds-pca9532.h`
Declares state enum and platform structs for PCA9532 LEDs, including per-LED runtime object `struct pca9532_led` with embedded `led_classdev` and work item, plus controller-wide PWM/PSC defaults and optional GPIO base. It depends on LED core, workqueues, I2C client presence, and DT bindings.

Integration role is board/controller configuration plus per-LED bookkeeping for the PCA9532 driver. Risk: `PCA9532_KEEP` is a special sentinel, not a hardware state, so callers must not treat it like the other enum values.

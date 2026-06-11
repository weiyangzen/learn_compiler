# Research: sources/bpf-next/drivers/leds/leds-rb532.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-rb532.c`
Purpose: tiny Routerboard 532 “user LED” driver exposing one static LED class device.

Important symbols/configuration: `rb532_led_set()` and `rb532_led_get()` wrap board latch helpers `set_latch_u5()`/`get_latch_u5()`. The singleton `rb532_uled` is named `uled` and defaults to the `nand-disk` trigger.

Dependencies/integration: platform driver `rb532-led`; architecture-specific GPIO/latch headers from `mach-rc32434`.

Risks/study notes: this is pure board glue with one global `led_classdev`, so it is tightly coupled to the RB532 platform model and not reusable. Behavior is entirely defined by the latch helper semantics from unavailable arch code.

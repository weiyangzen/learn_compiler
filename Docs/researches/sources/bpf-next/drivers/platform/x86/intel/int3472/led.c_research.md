# Research: sources/bpf-next/drivers/platform/x86/intel/int3472/led.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/int3472/led.c`
- Purpose: LED registration helper for discrete INT3472 GPIO LEDs.
- Important symbols: `int3472_led_set()`, `skl_int3472_register_led()`, lookup publication via `led_add_lookup()`.
- Dependencies/integration: LED class, GPIO descriptor, sensor name from discrete driver context.
- Risks/study notes: generated LED names sanitize `:` to `_`; unregister path also releases GPIOs.

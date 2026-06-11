# Research: sources/bpf-next/drivers/leds/leds-upboard.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-upboard.c`
Purpose: UP board LED driver that exposes FPGA-controlled status LEDs as simple LED class devices.

Important symbols/configuration: static profiles map board type to fixed names and bit positions in `UPBOARD_REG_FUNC_EN0`; `upboard_led_brightness_get()`/`set()` read and write a one-bit `regmap_field` per LED. UP and UP2 have different LED counts and color/name mappings.

Dependencies/integration: child platform device of the UP board FPGA MFD; probe inspects `fpga->fpga_data->type` and allocates one `upboard_led` per profile entry.

Risks/study notes: naming and LED inventory are hard-coded rather than DT-described. Brightness is binary only, mapped to the function-enable bits.

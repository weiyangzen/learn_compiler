# Research: sources/bpf-next/drivers/media/i2c/tvp514x.c

Source group: `group-002152-9eff54f081c2`
Grouped report: `Docs/researches/groups/group-002152-9eff54f081c2_research.md`

## `sources/bpf-next/drivers/media/i2c/tvp514x.c`
- Purpose: TI `TVP5146/47` analog video decoder subdev with register-cache based configuration, input/output routing, standard detection, basic picture controls, and pad-format exposure.
- Important symbols/config: `tvp514x_decoder` caches the register image plus active standard/format/routing; `tvp514x_reg_list_default[]` is the default register script; `tvp514x_detect()` validates chip IDs; `tvp514x_s_stream()` runs chip-specific power-on init sequences from `i2c_device_id`/OF match data and then writes the cached configuration; `tvp514x_s_std()`, `tvp514x_querystd()`, and `tvp514x_s_routing()` are the main video-facing entry points.
- Dependencies/integration/risks: depends on platform data or OF endpoint parsing for signal polarities, external enums/structs from `<media/i2c/tvp514x.h>`, and register definitions in `tvp514x_regs.h`; visible issues include `tvp514x_querystd()` doing `*std_id &= ...` instead of assigning the detected standard, and the AUTOGAIN control caching `0/1` into `tvp514x_regs[REG_AFE_GAIN_CTRL].val` even though hardware receives `0x0f/0x0c`, so cache and hardware diverge.

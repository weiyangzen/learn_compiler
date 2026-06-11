# Research: sources/bpf-next/drivers/input/misc/yealink.h

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/yealink.h`
Protocol and layout header for the Yealink phone driver. It defines `struct yld_ctl_packet`, command IDs such as `CMD_INIT`, `CMD_LCD`, `CMD_RING_NOTE`, and, when included with `_SEG/_PIC` macros, expands into the LCD segment/pictogram map plus line offsets/sizes (`LCD_LINE{1,2,3,4}_*`). Dependencies are purely compile-time: `yealink.c` relies on both the packet ABI and the generated `lcdMap[]` contents. Study note: this header is effectively both ABI specification and data table, so changes affect USB protocol semantics and the sysfs/LCD mapping logic simultaneously.

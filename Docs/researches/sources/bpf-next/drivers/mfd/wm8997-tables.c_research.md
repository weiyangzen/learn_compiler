# Research: sources/bpf-next/drivers/mfd/wm8997-tables.c

Source group: `group-002299-bba1fd6a6af9`
Grouped report: `Docs/researches/groups/group-002299-bba1fd6a6af9_research.md`

## `sources/bpf-next/drivers/mfd/wm8997-tables.c`
- Purpose: data-table file for WM8997/Arizona-class devices, containing silicon patch data, IRQ maps, readable/volatile filters, register defaults, and the final I2C regmap configuration.
- Important symbols: `wm8997_reva_patch[]` plus `wm8997_patch()` for rev-A workaround writes; exported IRQ chip descriptors `wm8997_aod` and `wm8997_irq`; `wm8997_reg_default[]`; `wm8997_readable_register()` and `wm8997_volatile_register()`; exported `wm8997_i2c_regmap`.
- Dependencies/configuration: depends on Arizona MFD core/register headers and `regmap`. The regmap is 32-bit addressed, 16-bit valued, with big-endian register/value formatting and `REGCACHE_MAPLE`.
- Integration role: this is declarative support code for a higher-level WM8997 core driver. It defines what registers exist, which ones are cacheable, which interrupts can be surfaced, and what boot-time patching must occur.
- Risks: the readable-register switch and default table are extremely large; maintenance mistakes can be hard to detect and may only appear as cache sync or access faults. `wm8997_patch()` only patches revision `0`; later rev-specific handling would need explicit extension.
- Study notes: there are two interrupt domains described here: normal IRQs (`wm8997_irq`, 5 status registers) and AOD IRQs (`wm8997_aod`, 1 register). This file is almost entirely policy/data rather than control flow.

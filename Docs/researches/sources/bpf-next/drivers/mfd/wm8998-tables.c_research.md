# Research: sources/bpf-next/drivers/mfd/wm8998-tables.c

Source group: `group-002299-bba1fd6a6af9`
Grouped report: `Docs/researches/groups/group-002299-bba1fd6a6af9_research.md`

## `sources/bpf-next/drivers/mfd/wm8998-tables.c`
- Purpose: equivalent Arizona-class data-table file for WM8998-family codecs, with rev-A patching, AOD/normal IRQ maps, readable/volatile register filters, default register cache contents, and I2C regmap config.
- Important symbols: `wm8998_rev_a_patch[]` and `wm8998_patch()`; `wm8998_aod` and `wm8998_irq`; `wm8998_reg_default[]`; `wm8998_readable_register()` and `wm8998_volatile_register()`; exported `wm8998_i2c_regmap`.
- Dependencies/configuration: same Arizona/regmap stack as WM8997. The regmap also uses 32-bit big-endian register addresses, 16-bit big-endian values, `WM8998_MAX_REGISTER = 0x31ff`, and `REGCACHE_MAPLE`.
- Integration role: supplies the chip-specific tables that let a generic Arizona core speak WM8998 correctly, especially around IRQ topology, register visibility, and cache restore behavior.
- Risks: `wm8998_patch()` unconditionally applies the rev-A patch sequence with no revision check visible here, unlike `wm8997_patch()`. Whether that is safe depends on the unseen caller contract. As with WM8997, correctness depends heavily on massive hand-maintained register lists.
- Study notes: compared with WM8997, this file exposes a broader IRQ surface and more signal-routing tables, reflecting the larger AIF/ASRC/SPDIF feature set. The AOD IRQ chip includes `wake_base` and `wake_invert`, which is a notable power-management distinction.

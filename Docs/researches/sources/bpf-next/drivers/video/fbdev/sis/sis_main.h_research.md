# Research: sources/bpf-next/drivers/video/fbdev/sis/sis_main.h

Source group: `group-003501-c83da4db70e2`
Grouped report: `Docs/researches/groups/group-003501-c83da4db70e2_research.md`

## `sources/bpf-next/drivers/video/fbdev/sis/sis_main.h`
- Header is effectively a data/configuration hub for `sis_main.c`: default fb var template, boot-parameter globals, supported PCI IDs/chip metadata, mode tables, refresh tables, LCD panel maps, CRT2/TV option maps, EDID timing helpers, and special-case machine timing tables.
- Important symbols:
  - `my_default_var` seeds `fb_info->var`.
  - `sisfb_chip_info[]` maps PCI driver data to chip family, VGA engine, cursor size, and bridge write-enable behavior.
  - `sisfb_pci_table[]` is the probe match table exported via `MODULE_DEVICE_TABLE`.
  - `sisbios_mode[]` is the canonical mode catalogue; its numeric indices are semantically important (`DEFAULT_MODE`, `MODE_FSTN_*`, `DEFAULT_MODE_848`, etc.).
  - `sis_lcd_data[]`, `sis300paneltype[]`, `sis310paneltype[]`, and `sis661paneltype[]` translate CR36 panel IDs into logical LCD types and default mode indices.
  - `sis_crt2type[]`, `sis_tvtype[]`, `sisfb_vrate[]`, `sisfb_ddcsmodes[]`, `sisfb_ddcfmodes[]`, and `mycustomttable[]` drive option parsing, refresh selection, EDID interpretation, and machine-specific timing quirks.
- Dependencies: includes `vstruct.h` and `sis.h`, so its constants are tightly coupled to lower-level chip flags/macros such as `LCD_*`, `CRT2_*`, `TV_*`, `VB2_*`, and cursor/queue sizing constants.
- Integration role:
  - Acts as the driver’s quasi-database. `sis_main.c` does most decision-making by indexing these arrays rather than computing capabilities dynamically.
  - Encodes ABI-relevant behavior indirectly because ioctl results, mode validation, and defaults all depend on these tables and index constants.
- Risks:
  - Many definitions are `static` in a header, which is safe only if inclusion is tightly controlled; otherwise it duplicates storage per translation unit.
  - Mode and panel logic depend on stable index values; inserting/reordering entries can break default-mode macros and special-case paths.
  - Hardware support is table-driven but sparse on comments, so mismatched flags or copied entries can create subtle invalid combinations.
- Study notes:
  - Treat `sisbios_mode[]` as the driver’s canonical mode namespace.
  - The custom timing table (`mycustomttable[]`) is the clearest map of platform-specific quirks the main driver expects to detect.

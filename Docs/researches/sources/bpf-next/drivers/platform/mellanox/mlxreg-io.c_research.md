# Research: sources/bpf-next/drivers/platform/mellanox/mlxreg-io.c

Source group: `group-003074-56b1fa31b4a9`
Grouped report: `Docs/researches/groups/group-003074-56b1fa31b4a9_research.md`

## `sources/bpf-next/drivers/platform/mellanox/mlxreg-io.c`
- Purpose: Generic regmap-backed sysfs register-access driver for Mellanox platform devices, exported as an hwmon device.
- Important symbols:
  - `mlxreg_io_get_reg()` is the core decoder/encoder for four attribute shapes:
    - active-low/single-bit controls (`bit == 0`)
    - raw full-register reads (`mask == 0`, `bit` full-width)
    - masked bitfields (`mask != 0`, `bit` is start position)
    - multi-register read-only values (`regnum > 1`)
  - Sysfs handlers: `mlxreg_io_attr_show()` and `mlxreg_io_attr_store()`.
  - `mlxreg_io_attr_init()` generates one hwmon attribute per `mlxreg_core_data` entry.
- Dependencies/configuration:
  - Consumes `struct mlxreg_core_platform_data` with `regmap`, attribute descriptions, and count.
  - Uses hwmon sysfs as the publication mechanism rather than bespoke sysfs groups.
- Integration role:
  - Reusable child driver instantiated by platform-specific orchestrators such as `mlxreg-dpu.c`, `mlxreg-lc.c`, and `nvsw-sn2201.c`.
- Risks:
  - Bitfield encoding rules are compact but subtle; mistakes in platform data can invert logic or write the wrong bits.
  - Multi-register attributes are read-only in practice here; store path always writes only `data->reg`.
  - User writes are only length-checked against `MLXREG_IO_ATT_SIZE`, not against per-field numeric range.
- Study notes:
  - This driver is a thin interpreter for `mlxreg_core_data`; most board-specific behavior lives in platform-data tables, not code branches.

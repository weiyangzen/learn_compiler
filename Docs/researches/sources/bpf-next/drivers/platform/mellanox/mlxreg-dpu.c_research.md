# Research: sources/bpf-next/drivers/platform/mellanox/mlxreg-dpu.c

Source group: `group-003074-56b1fa31b4a9`
Grouped report: `Docs/researches/groups/group-003074-56b1fa31b4a9_research.md`

## `sources/bpf-next/drivers/platform/mellanox/mlxreg-dpu.c`
- Purpose: Nvidia DPU platform driver that instantiates register-access and hotplug child devices for a DPU-attached FPGA/CPLD management plane reached over I2C/regmap.
- Important symbols:
  - Register map definitions cover FPGA version/PN, reset causes, power-good, health, aggregation, and general-purpose control/status.
  - Platform data tables:
    - `mlxreg_dpu_io_data[]` for generic sysfs-accessible registers
    - `mlxreg_dpu_power_events_items_data[]` and `mlxreg_dpu_health_events_items_data[]` for hotplug/health items
    - `mlxreg_dpu_default_hotplug_data` binds items to aggregation register layout.
  - `mlxreg_dpu_config_init()` validates DPU type from `MLXREG_DPU_REG_CONFIG3_OFFSET`, copies hotplug data, then registers `"mlxreg-io"` and `"mlxreg-hotplug"` child platform devices.
- Dependencies/configuration:
  - Uses `regmap` over I2C with 16-bit register addresses / 8-bit values.
  - Depends on generic Mellanox helper drivers `mlxreg-io` and `mlxreg-hotplug`.
  - Currently only recognizes `MLXREG_DPU_BF3`.
- Integration role:
  - Works as an orchestration layer: create top-level I2C client, build regmap, then hand platform data to reusable subdrivers.
- Risks:
  - Hardware support is explicitly single-type; unknown `CONFIG3` value returns `-ENODEV`.
  - Hotplug data is deep-copied and then mutated by subdrivers, so structure-layout compatibility with `mlxreg-hotplug` matters.
  - Probe depends on platform data having a filled `hpdev.brdinfo`; no fallback discovery.
- Study notes:
  - The file is mostly declarative hardware description plus child-driver composition, not standalone register logic.

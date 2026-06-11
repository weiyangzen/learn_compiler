# Research: sources/bpf-next/drivers/platform/mellanox/nvsw-sn2201.c

Source group: `group-003074-56b1fa31b4a9`
Grouped report: `Docs/researches/groups/group-003074-56b1fa31b4a9_research.md`

## `sources/bpf-next/drivers/platform/mellanox/nvsw-sn2201.c`
- Purpose: Nvidia SN2201 platform driver that brings up the board’s LPC/I2C/CPLD hierarchy, registers generic IO/LED/watchdog/hotplug subdrivers, and creates static plus hotplugged I2C devices.
- Important symbols:
  - Large register map for board control/status, PSU/fan/ASIC events, resets, LEDs, and watchdog.
  - Resource setup:
    - LPC I/O resource `nvsw_sn2201_lpc_io_resources`
    - IRQ resources for hotplug and I2C controller (`nvsw_sn2201_cpld_res`, `nvsw_sn2201_lpc_res`)
  - Platform data tables:
    - hotplug items in `nvsw_sn2201_items[]` and busbar variant `nvsw_sn2201_busbar_items[]`
    - static I2C device inventory in `nvsw_sn2201_static_brdinfo[]` and busbar variant
    - child-driver data for IO, LEDs, watchdog, hotplug, and I2C controller
  - Two-phase bring-up:
    - `nvsw_sn2201_config_pre_init()` registers `"i2c_mlxcpld"`
    - `nvsw_sn2201_i2c_completion_notify()` creates mux/CPLD devices, regmap, and board subdrivers
- Dependencies/configuration:
  - ACPI match: `NVSN2201`.
  - Uses DMI SKU check (`HI168`) to switch between normal and “external power / busbar” inventories.
  - Relies on generic child drivers: `"mlxreg-io"`, `"leds-mlxreg"`, `"mlx-wdt"`, `"mlxreg-hotplug"`, `"i2c_mlxcpld"`.
- Integration role:
  - Top-level board orchestrator; most functional behavior is delegated into reusable subdrivers once the CPLD regmap and bus topology exist.
- Risks:
  - Multi-stage initialization has many cleanup edges: controller, mux, dummy CPLD client, regmap defaults, subdrivers, static devices.
  - Static device arrays are assigned directly rather than deep-copied, so mutation assumptions matter.
  - Adapter lifetime handling is subtle: some paths `i2c_get_adapter()` then later `i2c_put_adapter()` in destroy paths; review is warranted when changing ownership rules.
- Study notes:
  - Useful example of a platform driver that bootstraps its own management bus before instantiating board functionality.
  - The busbar vs non-busbar split is data-driven; core control flow is shared.

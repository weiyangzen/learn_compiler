# Research: sources/bpf-next/drivers/platform/mellanox/mlx-platform.c

Source group: `group-003073-782c6cc5a6fb`
Grouped report: `Docs/researches/groups/group-003073-782c6cc5a6fb_research.md`

## `sources/bpf-next/drivers/platform/mellanox/mlx-platform.c`

Purpose: top-level Mellanox/NVIDIA platform driver that detects a board SKU via DMI or ACPI, exposes CPLD-backed hardware control/status through `regmap`, and instantiates child platform devices for I2C, hotplug, LEDs, register I/O, fans, watchdogs, and DPU modules. It is effectively a board-description layer encoded in C tables.

Important symbols/configuration:
- `struct mlxplat_priv`: runtime state for spawned child devices, regmap, IRQ/resource ownership, and I2C init state.
- Huge `MLXPLAT_CPLD_LPC_REG_*` and mask macro set: ABI-like register map for the CPLD/LPC interface; this file hardcodes offsets, bit masks, bus numbering, watchdog formats, fan/PSU topology, and PCI IDs for optional FPGA bridges.
- `mlxplat_mlxcpld_*_data` / `*_items` / `*_regs_io_data` / `*_led_data` / `*_fan_data` / `*_wd_*`: static board-family descriptors consumed by downstream drivers such as `mlxreg-hotplug`, `leds-mlxreg`, `mlxreg-io`, `mlxreg-fan`, `mlx-wdt`, and `mlxreg-dpu`.
- `mlxplat_dmi_table`: primary board selection mechanism. Each callback mutates global configuration pointers like `mlxplat_hotplug`, `mlxplat_led`, `mlxplat_regs_io`, `mlxplat_fan`, `mlxplat_wd_data[]`, `mlxplat_i2c`, `mlxplat_regmap_config`, mux tables, and bus limits.
- Regmap plumbing: `mlxplat_mlxcpld_reg_read/write`, `mlxplat_mlxcpld_*_reg()`, and several `regmap_config` variants select different default register initializations for default/NG/comex/rack-switch/modular/smart-switch systems.
- Device-init paths: LPC I/O port mapping (`mlxplat_lpc_cpld_device_init`) or PCI Lattice bridge mapping (`mlxplat_pci_fpga_devices_init`), then `mlxplat_i2c_main_init`, mux creation, and finally child device registration.

Dependencies/integration role:
- Kernel subsystems: DMI, ACPI, platform bus, PCI, I2C, regmap, reboot/poweroff, DMA setup.
- Child-driver contract is data-driven through `struct mlxreg_core_*` and `i2c_mux_reg_platform_data`; this file does not implement hotplug/fan/LED logic itself, it configures specialized drivers.
- `completion_notify` callbacks connect I2C main bus bring-up to mux topology creation and then to child platform device registration.
- Optional PCI FPGA path substitutes for plain LPC-mapped access and also exposes extra I2C/JTAG bridge BARs to child drivers.

Risks:
- Heavy reliance on global mutable state (`mlxplat_*` pointers, mux arrays, `mlxplat_dev`, bridge globals) makes probe ordering and reentrancy fragile; the design assumes essentially one active platform instance.
- Large duplicated static tables are hard to audit; mismatched masks/counts/slots/board numbers are a realistic maintenance bug source.
- Error unwinding is manual and index-sensitive in multi-stage registration paths (`mlxplat_platdevs_init`, mux setup, PCI init).
- `pm_power_off` and reboot notifier are globally overridden for some SKUs; incorrect matching or failed cleanup would affect system-wide power semantics.
- Register access policy is whitelist-based and enormous; adding new CPLD registers requires updating readable/writeable/volatile/default tables consistently.
- `mlxplat_mlxcpld_verify_bus_topology()` mutates mux parent/base numbering in place, so repeated or unexpected init paths could compound shifts.

Study notes:
- Read this file as a declarative hardware inventory plus a thin orchestration layer. Most of the file is board-family data, not control flow.
- The main control sequence is `mlxplat_init` -> DMI callback selects tables -> `mlxplat_probe` -> logic-device mapping -> regmap init/default writes -> I2C main device -> mux devices -> hotplug/LED/IO/fan/watchdog/DPU child devices.
- Board differentiation happens along a few axes: mux topology, hotplug item sets, LED schema, sysfs register map, fan telemetry layout, watchdog version, and regmap defaults.
- Special-case behaviors worth tracking are power-button shutdown, intrusion latch handling, watchdog capability auto-upgrade to type3, and smart-switch DPU child enumeration.

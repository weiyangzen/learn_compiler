# Research: sources/bpf-next/drivers/mfd/upboard-fpga.c

Source group: `group-002297-196fcff7733e`
Grouped report: `Docs/researches/groups/group-002297-196fcff7733e_research.md`

## `sources/bpf-next/drivers/mfd/upboard-fpga.c`
Purpose: MFD core for the UP Board FPGA, exposing a GPIO-bitbanged register interface, firmware identification, and child devices for pinctrl and LEDs.

Important symbols/configuration:
- Bit-level protocol constants: `UPBOARD_ADDRESS_SIZE`, `UPBOARD_REGISTER_SIZE`, `UPBOARD_READ_FLAG`.
- `upboard_fpga_read()` / `upboard_fpga_write()` implement a custom serial protocol by toggling `clear`, `strobe`, `datain`, and `dataout` GPIOs.
- Two `regmap_config`s (`upboard_up_regmap_config`, `upboard_up2_regmap_config`) differ mainly in allowed register ranges, selected through ACPI match data.
- `upboard_fpga_get_firmware_version()` validates manufacturer ID from `UPBOARD_REG_PLATFORM_ID`, reads firmware version from `UPBOARD_REG_FIRMWARE_ID`, and enforces `UPBOARD_FW_ID_MAJOR_SUPPORTED == 0`.
- `DEVICE_ATTR_RO(upboard_fpga_version)` exposes the parsed firmware version through sysfs.
- `upboard_up_mfd_cells[]` creates `upboard-pinctrl` and `upboard-leds` child devices.

Dependencies and integration role:
- Depends on GPIO descriptors, regmap custom bus callbacks, ACPI match tables, sysfs, and MFD core.
- It is the parent abstraction for FPGA-backed board features; child drivers talk through the regmap rather than bitbanging GPIO themselves.

Risks:
- `devm_regmap_init()` is called before `upboard_fpga_gpio_init()`, so the regmap exists before GPIOs are populated; safe only because no accesses occur before init completes.
- Custom GPIO toggling uses non-sleeping `gpiod_set_value()` / `gpiod_get_value()` and assumes the underlying GPIO provider is suitable for that usage.
- Firmware compatibility is strict on major version only; minor/patch/build are informational.
- Child cell set is fixed to `upboard_up_mfd_cells` for both matched FPGA types.

Study notes:
- Good example of regmap being used on top of a nonstandard transport implemented entirely in software GPIO sequencing.
- The access tables define the hardware-visible ABI for child drivers more clearly than the probe logic does.

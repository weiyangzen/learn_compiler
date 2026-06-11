# Research: sources/bpf-next/drivers/i2c/busses/i2c-gpio.c

Source group: `group-001909-fc7cf3d159e6`
Grouped report: `Docs/researches/groups/group-001909-fc7cf3d159e6_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-gpio.c`
- Purpose: generic bit-banged I2C master over two GPIO descriptors, using the common `i2c-algo-bit` engine.
- Key symbols: `struct i2c_gpio_private_data` bundles SDA/SCL descriptors, adapter, `i2c_algo_bit_data`, parsed platform/firmware properties, plus optional fault-injector state; `i2c_gpio_get_properties()` maps DT/ACPI booleans like open-drain, output-only, no-pullup, delay and timeout.
- Flow/dependencies: `i2c_gpio_probe()` acquires GPIOs via `devm_gpiod_get*`, configures callbacks (`setsda/setscl/getsda/getscl`), chooses timing defaults, then registers the bus with `i2c_bit_add_numbered_bus()`; depends on gpiod, firmware property API, and `i2c-algo-bit`.
- Risks/study notes: output-only SCL mode explicitly breaks strict protocol but is tolerated; slow sleepable GPIOs only warn and may hurt timing; with `CONFIG_I2C_GPIO_FAULT_INJECTOR`, debugfs can force incomplete transfers, arbitration loss, or induced panic, so that code is test-only but security-sensitive.

# Research: sources/bpf-next/drivers/i2c/i2c-core-acpi.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/i2c-core-acpi.c`
- Purpose: ACPI support layer for I2C core: enumerate ACPI-described clients, derive bus speed, resolve IRQs, create clients from `I2cSerialBus` resources, and optionally provide an ACPI GSBUS OpRegion handler.
- Important symbols/config: `i2c_acpi_get_i2c_resource()`, `i2c_acpi_find_bus_speed()`, `i2c_acpi_get_irq()`, ACPI notifier `i2c_acpi_notifier`, force-speed ID tables for specific touch devices, and `CONFIG_ACPI_I2C_OPREGION` handler code.
- Dependencies: ACPI device/resource walking APIs, I2C core client/adapter lookup helpers, firmware-node integration, and SMBus/I2C transfer primitives.
- Integration role: adapter drivers call helpers to enumerate children and derive clock speed; hotplug/reconfiguration is handled by the ACPI notifier; OpRegion support routes AML GSBUS accesses through temporary `i2c_client` objects.
- Risks: speed selection is policy-heavy and includes hardcoded device-ID overrides to force 100kHz or 400kHz; OpRegion multibyte access allocates temporary buffers/clients and depends on AML-provided protocol correctness.
- Study notes: the core lookup object `struct i2c_acpi_lookup` threads through enumeration, speed discovery, and indexed-resource client creation, so it is the central data structure to follow.

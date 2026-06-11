# Research: sources/bpf-next/drivers/mfd/madera-core.c

Source group: `group-002291-51cc664c6011`
Grouped report: `Docs/researches/groups/group-002291-51cc664c6011_research.md`

## `sources/bpf-next/drivers/mfd/madera-core.c`
Purpose: Core MFD/power-management layer for Cirrus Logic Madera audio codecs, covering bring-up, reset handling, patching, runtime PM, regulator/clock sequencing, and child device registration.

Important symbols/configuration:
- Device-specific child tables (`cs47l15_devs`, `cs47l35_devs`, `cs47l85_devs`, `cs47l90_devs`, `cs47l92_devs`) encode subdevice inventory and required parent supplies.
- `madera_name_from_type()` maps enum type to user-facing name and is exported.
- Boot/reset helpers: `madera_wait_for_boot_noack`, `madera_wait_for_boot`, `madera_soft_reset`, `madera_enable_hard_reset`, `madera_disable_hard_reset`.
- Runtime PM ops handle DCVDD, reset behavior, boot polling, and regcache sync.
- `madera_dev_init()` is the major bring-up routine: clocks, reset GPIO, regulators, hard/soft reset, silicon ID verification, patch selection, 32k clock enable, runtime PM, child add.
- `madera_dev_exit()` tears down children, PM, regulators, clocks, and reset state.

Dependencies/integration:
- Depends on regmap, regulators, clocks, GPIO reset line, runtime PM, MFD, and patch/regmap definitions declared in `madera.h` and other files not shown.
- Some variants need an `madera-ldo1` child before `DCVDD` lookup.
- OF match table is exported for bus frontends.

Risks:
- Complex sequencing; failure paths must balance hard reset, multiple regulators, regcache mode, runtime PM, and child shutdown order.
- Uses non-devm regulator get/put and non-devm `mfd_add_devices()` intentionally for teardown ordering.
- Variant support is compile-time gated with `IS_ENABLED(CONFIG_MFD_CS47Lxx)` and runtime silicon ID matching.
- Behavior differs when reset GPIO is missing or `reset_errata` applies.

Study notes:
- This is the actual Madera “brains”; I2C/SPI frontends only provide transport.
- Pay attention to the distinction between 16-bit and 32-bit regmaps and to why BOOT_DONE must be acknowledged.

## `sources/bpf-next/drivers/mfd/cs47l90-tables.c`
Purpose: regmap metadata and silicon patch data for the Cirrus CS47L90 MFD/audio codec. The file defines the default 16-bit register image, identifies readable/volatile ranges for 16-bit and 32-bit access paths, and exports four `regmap_config` variants for SPI/I2C plus a `cs47l90_patch()` helper.

Important symbols/configuration:
- `cs47l90_reva_16_patch[]`: ordered `reg_sequence` workaround applied through `regmap_register_patch()` to `madera->regmap`.
- `cs47l90_reg_default[]`: very large `reg_default` table establishing cache/reset defaults for clocks, FLLs, AIFs, mixers, DSP/FX, GPIO, IRQ masks, ANC/FCL/FCR coefficients, etc.
- `cs47l90_is_adsp_memory()`: whitelists 32-bit DSP memory windows by raw address range.
- `cs47l90_16bit_readable_register()` / `_volatile_register()`: exhaustive switch-based policy for the 16-bit register map.
- `cs47l90_32bit_readable_register()` / `_volatile_register()`: policy for write sequencer, OTP, DSP config/error registers, plus ADSP memory windows.
- Exported configs: `cs47l90_16bit_spi_regmap`, `cs47l90_16bit_i2c_regmap`, `cs47l90_32bit_spi_regmap`, `cs47l90_32bit_i2c_regmap`. SPI variants use `pad_bits = 16`; 32-bit variants use `reg_stride = 2`; all use big-endian formatting and `REGCACHE_MAPLE`.

Dependencies/integration:
- Depends on regmap core, Linux device/module infrastructure, and the shared Madera register namespace from `<linux/mfd/madera/{core,registers}.h>` plus local `"madera.h"`.
- Intended to be consumed by the Madera core/transport drivers through `struct madera` fields `regmap` and `regmap_32bit`.

Risks:
- The readable-register whitelist is manually curated and extremely large; omissions or stale constants can create silent access failures.
- Default IRQ masks are all `0xffff`, so interrupt enablement depends on later driver stages.
- The patch is revision-specific by naming, but this file itself does not gate by hardware revision.
- ADSP memory windows are hardcoded address ranges; any mismatch with silicon layout breaks 32-bit access classification.

Study notes:
- The file is mostly declarative; the main logic is regmap policy selection.
- Compare the 16-bit default table with the patch sequence to see which reset defaults are intentionally overridden at probe.
- The distinction between transport-level formatting (`pad_bits`, `val_bits`, `reg_stride`) and logical readable/volatile policy is the key structural pattern here.

## `sources/bpf-next/drivers/mfd/cs47l92-tables.c`
Purpose: equivalent regmap/patch table file for CS47L92, with both 16-bit and 32-bit revision-A patches and narrower hardware capability than CS47L90.

Important symbols/configuration:
- `cs47l92_reva_16_patch[]` and `cs47l92_reva_32_patch[]`: paired patch sequences; `cs47l92_patch()` applies both, first to `madera->regmap`, then to `madera->regmap_32bit`.
- `cs47l92_reg_default[]`: reset/cache defaults for the CS47L92 register set. Compared with CS47L90, this part exposes fewer GPIOs, fewer DSP/ASRC/ISRC resources, and different FLL register layouts/defaults.
- `cs47l92_is_adsp_memory()`: only four DSP memory windows are exposed.
- `cs47l92_16bit_readable_register()` / `_volatile_register()`: readable and volatile policies using many range cases and some CS47L92-specific constants such as `CS47L92_FLL1_CONTROL_7`, `CS47L92_AIF3TX5MIX_*`.
- `cs47l92_32bit_readable_register()` / `_volatile_register()`: only write sequencer, OTP HPDET calibration, `DSP1` config/error block, and ADSP memory are readable/volatile.
- Exported regmaps mirror the CS47L90 structure; SPI uses `pad_bits = 16`, 32-bit maps use `reg_stride = 2`, all big-endian, all `REGCACHE_MAPLE`.

Dependencies/integration:
- Same core dependencies as CS47L90: regmap, device/module, Madera register headers, and local `"madera.h"`.
- Integrates with a `struct madera` instance that must provide both 16-bit and 32-bit regmaps, since probe patching requires both.

Risks:
- Patch application is split across two regmaps; failure after the 16-bit patch leaves partial device state.
- The large whitelist is again hand-maintained; this part’s use of both generic `MADERA_*` and chip-specific `CS47L92_*` constants increases maintenance burden.
- IRQ mask defaults are not all fully masked like CS47L90; behavior depends more on the encoded default mask policy in the table.
- 32-bit support is limited to one DSP block plus ADSP memory windows, so callers must not assume CS47L90-like breadth.

Study notes:
- The useful comparison is against `cs47l90-tables.c`: CS47L92 is a smaller derivative with more targeted 32-bit access.
- The two-stage patching path is the biggest behavioral difference.
- The regmap callbacks encode the hardware feature matrix more clearly than the default table alone.

## `sources/bpf-next/drivers/mfd/cs5535-mfd.c`
Purpose: PCI MFD core for the CS5535/CS5536 southbridge ISA bridge. It exposes BAR-backed function blocks as child devices.

Important symbols/configuration:
- `enum cs5535_mfd_bars`: hardcoded BAR index contract from the chipset spec: SMB, GPIO, MFGPT, PMS, ACPI.
- `cs5535_mfd_resources[NR_BARS]`: global resource array filled from `pci_resource_start/end()`.
- `cs5535_mfd_cells[]`: standard child devices: `cs5535-smb`, `cs5535-gpio`, `cs5535-mfgpt`, `cs5535-pms`.
- `cs5535_olpc_mfd_cells[]`: OLPC-only ACPI-backed children: `olpc-xo1-pm-acpi`, `olpc-xo1-sci-acpi`.
- `cs5535_mfd_probe()`: enables PCI device, populates resource descriptors, requests `PMS_BAR`, registers standard MFD children, optionally requests `ACPI_BAR` and registers OLPC children.
- `cs5535_mfd_remove()`: removes children, releases requested BARs, disables the device.
- PCI binding via `cs5535_mfd_pci_tbl[]` for National/AMD device IDs and `module_pci_driver()`.

Dependencies/integration:
- Depends on PCI core, MFD core, and `machine_is_olpc()` from `<asm/olpc.h>`.
- Integration pattern is classic MFD: one PCI function owns the BARs and hands subranges to platform children.

Risks:
- `cs5535_mfd_resources` is static/global, so multiple devices would share the same resource storage; that is fine only if the platform assumption is effectively one device.
- Only `PMS_BAR` and conditional `ACPI_BAR` are explicitly requested; the other BARs are described to children without parent-side reservation in this file.
- The success log always prints `ARRAY_SIZE(cs5535_mfd_cells)` and does not include the optional OLPC children count.

Study notes:
- This is small but important glue: BAR enumeration and error unwinding are the main logic.
- Probe/remove symmetry is clean; follow the labels to understand the staged resource ownership model.
- The OLPC path is platform-specific augmentation rather than generic chipset support.

## `sources/bpf-next/drivers/mfd/da903x.c`
Purpose: base I2C/MFD/IRQ driver for Dialog DA9030 and DA9034 PMICs. It provides register access helpers, event masking/unmasking, notifier-based IRQ fanout, and platform subdevice creation.

Important symbols/configuration:
- Register address macros split per chip family: `DA9030_*` and `DA9034_*`.
- `struct da903x_chip_ops`: per-chip method table for init, event mask handling, event readout, and status readout.
- `struct da903x_chip`: runtime state including `i2c_client`, selected ops, `events_mask`, mutex, deferred IRQ work, and `blocking_notifier_head`.
- Low-level SMBus helpers: `__da903x_read`, `__da903x_reads`, `__da903x_write`, `__da903x_writes`.
- Exported API for subdrivers: `da903x_{read,reads,write,writes,set_bits,clr_bits,update}`, plus notifier registration and `da903x_query_status()`.
- Chip-specific init paths:
  - `da9030_init_chip()` reads chip ID and writes `DA9030_SYS_CTRL_A = 0xE8`.
  - `da9034_init_chip()` does additional undocumented register writes for SRAM retention, ONKEY shutdown, LED workaround, and TV rail effectiveness.
- IRQ flow:
  - Probe masks all events (`events_mask = 0xffffffff`), writes masks, clears pending events, and requests a falling-edge IRQ.
  - `da903x_irq_handler()` disables IRQ and schedules `irq_work`.
  - `da903x_irq_work()` repeatedly reads events, filters masked bits, calls the notifier chain, then re-enables IRQ.
- Subdevice creation/removal:
  - `da903x_add_subdevs()` allocates/platform-registers children from `struct da903x_platform_data`.
  - `da903x_remove_subdevs()` unregisters all children with `device_for_each_child()`.

Dependencies/integration:
- Depends on I2C/SMBus, platform devices, Linux notifier chains, workqueues, and external `struct da903x_platform_data` / `struct da903x_subdev_info` from `<linux/mfd/da903x.h>`.
- Integration is platform-data-driven: this core does not declare fixed MFD cells, unlike newer `mfd_add_devices()` users.

Risks:
- `da903x_probe()` dereferences `pdata` without checking for `NULL`; missing platform data would crash.
- `da903x_register_notifier()` and `_unregister_notifier()` ignore return values from chip op mask updates.
- `da903x_query_status()` ignores the return code from `read_status()`, so I/O failure is indistinguishable from “status bits not set”.
- Several init writes in `da9034_init_chip()` ignore errors entirely.
- The IRQ work loop assumes event registers eventually drain; a persistent unreadable or retriggering condition could cause repeated work until read failure or masked-zero.
- `da903x_remove()` does not explicitly cancel pending `irq_work`, relying on device teardown context.

Study notes:
- The core design pattern is “single generic driver + per-chip ops table”.
- Event masks are maintained as a software shadow and pushed as packed little-endian byte arrays.
- This is older-style MFD infrastructure: platform data and manual `platform_device_alloc/add` rather than descriptor-based registration.

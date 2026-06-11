## `sources/bpf-next/drivers/i2c/Kconfig`
Purpose: top-level I2C subsystem configuration menu. It defines core enablement (`CONFIG_I2C`), optional userspace/dev interfaces (`I2C_CHARDEV`), mux/ATR/slave/debug features, and pulls in subordinate menus for muxes, algorithms, and bus drivers.

Important symbols/configuration: `I2C` selects `RT_MUTEXES` and `IRQ_DOMAIN`; `ACPI_I2C_OPREGION` is only valid with built-in I2C plus ACPI; `I2C_HELPER_AUTO` hides manual algorithm selection unless disabled; `I2C_SLAVE` gates slave backends; debug booleans drive `-DDEBUG` in Makefiles. Integration role: this file is the configuration root for everything under `drivers/i2c/`. Risks/study notes: several options are deliberately constrained by built-in/module combinations (`I2C_STUB depends on m`, `ACPI_I2C_OPREGION depends on I2C=y`), so kernel build behavior changes materially with link mode.

## `sources/bpf-next/drivers/i2c/Makefile`
Purpose: build composition for the I2C core subtree. It assembles `i2c-core` from base, SMBus, and optional ACPI/OF/slave pieces, then conditionally builds helper modules and subdirectories.

Important symbols/configuration: `obj-$(CONFIG_I2C)` builds `i2c-core.o`; `i2c-core-y` lists internal objects; `obj-y += algos/ busses/ muxes/` always descends into those directories; `ccflags-$(CONFIG_I2C_DEBUG_CORE) := -DDEBUG` enables debug code paths. Integration role: this is the central link map connecting Kconfig selections to actual objects. Risk/study note: some functionality is split between always-linked pieces and separately selectable helper modules (`i2c-smbus`, `i2c-dev`, `i2c-mux`), so symbol availability depends on both core and helper config.

## `sources/bpf-next/drivers/i2c/algos/Kconfig`
Purpose: configuration menu for legacy/helper I2C algorithm implementations. It is only visible when `I2C_HELPER_AUTO` is off, so most users never interact with it directly.

Important symbols: `I2C_ALGOBIT`, `I2C_ALGOPCF`, `I2C_ALGOPCA`. Integration role: these algorithms are selected by low-level bus drivers needing software bit-banging or specific controller helper logic. Risk/study note: hidden-by-default visibility means manual builds or unusual external drivers are the main consumers.

## `sources/bpf-next/drivers/i2c/algos/Makefile`
Purpose: build rules for algorithm helper objects. It maps each algorithm config to its object and enables debug builds for algorithm code.

Important symbols/configuration: `obj-$(CONFIG_I2C_ALGOBIT)`, `obj-$(CONFIG_I2C_ALGOPCF)`, `obj-$(CONFIG_I2C_ALGOPCA)`; `ccflags-$(CONFIG_I2C_DEBUG_ALGO) := -DDEBUG`. Integration role: provides reusable algorithm implementations that bus drivers can bind through `struct i2c_algorithm`. Risk/study note: debug behavior is compile-time, so diagnostics exist only when the config is enabled.

## `sources/bpf-next/drivers/i2c/algos/i2c-algo-bit.c`
Purpose: generic bit-banging master algorithm for adapters that expose SCL/SDA set/get callbacks. It implements start/restart/stop, byte TX/RX, address phases, retries, optional bus self-test, and registration helpers.

Important symbols: `struct i2c_algo_bit_data` callbacks (`setsda`, `setscl`, `getsda`, `getscl`, `pre_xfer`, `post_xfer`), exported `i2c_bit_algo`, and exported registration helpers `i2c_bit_add_bus()` / `i2c_bit_add_numbered_bus()`. Dependencies: Linux I2C core APIs, timing helpers, jiffies timeouts, and adapter-provided GPIO-like primitives. Integration role: many simple bus drivers select `I2C_ALGOBIT` and hand this file an `algo_data` block rather than implementing a hardware protocol engine themselves. Risks/study notes: arbitration loss is only noted as FIXME and not fully handled; missing `getscl` disables clock-stretch detection and attaches a quirk; `I2C_M_RECV_LEN` mutates `msg->len` in place, so callers must tolerate that.

## `sources/bpf-next/drivers/i2c/algos/i2c-algo-pca.c`
Purpose: algorithm backend for Philips/NXP PCA9564 and PCA9665 parallel-to-I2C controllers. It drives a controller state machine through register callbacks and adapts initialization depending on detected chip type.

Important symbols: adapter callbacks/macros (`write_byte`, `read_byte`, `reset_chip`, `wait_for_completion_cb`), `pca_xfer()`, chip probe/init helpers, and exported `i2c_pca_add_bus()` / `i2c_pca_add_numbered_bus()`. Dependencies: `linux/i2c-algo-pca.h` register/struct definitions plus I2C core registration. Integration role: shared logic for platform/ISA PCA bus drivers selected via `I2C_ALGOPCA`. Risks/study notes: control flow is tightly coupled to hardware status codes (`0x08`, `0x18`, `0x38`, etc.); reset paths reapply cached timing settings, so understanding `bus_settings` persistence is important.

## `sources/bpf-next/drivers/i2c/algos/i2c-algo-pcf.c`
Purpose: algorithm backend for PCF8584-based adapters. It performs controller init/detection, multi-message transfers, restart/stop sequencing, and basic arbitration-loss handling.

Important symbols: controller access callbacks in `struct i2c_algo_pcf_data`, `pcf_xfer()`, `pcf_init_8584()`, and exported `i2c_pcf_add_bus()`. Dependencies: public header `linux/i2c-algo-pcf.h` plus local register macro header `"i2c-algo-pcf.h"`. Integration role: reusable protocol engine for drivers such as `i2c-elektor` and `i2c-icy` that select `I2C_ALGOPCF`. Risks/study notes: timeout handling returns mixed errors (`-EINTR`, `-EREMOTEIO`, `-1`), read flow uses dummy-read semantics required by PCF8584, and LAB recovery resets the controller and assumes callers will not try further cleanup.

## `sources/bpf-next/drivers/i2c/algos/i2c-algo-pcf.h`
Purpose: local register/bitfield definition header for the PCF8584 controller. It encodes control/status bits, clock options, transmission rate encodings, and register-bank selectors.

Important symbols: control bits like `I2C_PCF_PIN`, `I2C_PCF_ESO`, start/stop presets, status bits like `I2C_PCF_LAB`/`I2C_PCF_BB`, and clock/transmission macros. Integration role: shared constant layer for `i2c-algo-pcf.c`. Risk/study note: `I2C_PCF_AD0` and `I2C_PCF_LRB` alias the same bit value, so meaning depends on context.

## `sources/bpf-next/drivers/i2c/busses/Kconfig`
Purpose: large menu of concrete I2C/SMBus bus-controller drivers. It expresses architecture, firmware, and feature dependencies, and often uses `select` to pull in helper algorithms or subsystem features.

Important symbols/configuration: examples include `I2C_GPIO` selecting `I2C_ALGOBIT`, `I2C_PCA_PLATFORM` selecting `I2C_ALGOPCA`, `I2C_AMD_ASF` depending on `I2C_PIIX4` and selecting `I2C_SLAVE`, and many SoC/PCI/ACPI guards. Integration role: maps hardware families to driver objects built in `busses/Makefile`. Risks/study notes: some options encode non-obvious build/link constraints (`I2C_I801_MUX`, `I2C_DESIGNWARE_*` dependency formulas, slave experimental warnings), so configuration review matters as much as code review here.

## `sources/bpf-next/drivers/i2c/busses/Makefile`
Purpose: object manifest for all concrete bus drivers. It conditionally builds dozens of PCI/platform/USB/ISA/virtual drivers and some composite objects.

Important symbols/configuration: plain mappings (`obj-$(CONFIG_I2C_ALI1535) += i2c-ali1535.o`), composite builds (`i2c-at91-y`, `i2c-designware-core-y`, `i2c-stm32f7-drv-y`, `i2c-octeon-y`), and `ccflags-$(CONFIG_I2C_DEBUG_BUS) := -DDEBUG`. Integration role: binds Kconfig selections to driver binaries and shared object composition. Risk/study note: a few configs intentionally reuse common objects across distinct drivers (`i2c-viai2c-common.o`, `i2c-pasemi-core.o`, `i2c-octeon-core.o`), which is useful when tracing shared behavior.

## `sources/bpf-next/drivers/i2c/busses/i2c-acorn.c`
Purpose: very small platform-specific Acorn IOC/IOMD driver that exposes the machine’s I2C lines through the generic bit-banging algorithm. It preserves unrelated IOC control bits while toggling SCL/SDA.

Important symbols: `force_ones`, `ioc_setscl()`, `ioc_setsda()`, `ioc_getscl()`, `ioc_getsda()`, static `i2c_algo_bit_data ioc_data`, and adapter `ioc_ops`. Dependencies: Acorn IOC register accessors (`ioc_readb/ioc_writeb`) and `i2c_bit_add_numbered_bus()`. Integration role: example of a thin hardware wrapper around `i2c-algo-bit`. Risks/study notes: global `force_ones` mirrors output state because readback may not reflect driven values; there is no explicit remove path since this is init-time static registration.

## `sources/bpf-next/drivers/i2c/busses/i2c-ali1535.c`
Purpose: PCI SMBus host driver for ALI M1535 southbridge hardware. It probes resources, enables controller bits, executes SMBus transactions via I/O ports, and exposes an `smbus_xfer` algorithm.

Important symbols: register offsets/macros around `ali1535_smba`, `ali1535_setup()`, `ali1535_transaction()`, `ali1535_access()`, and the singleton `ali1535_adapter`. Dependencies: PCI config space, ACPI region conflict checks, raw port I/O, I2C core adapter registration. Integration role: one of several legacy ALI/AMD-style SMBus host drivers under `busses/`. Risks/study notes: controller state is global/singleton, bus collisions and no-response share one status bit, and recovery logic depends on host/controller reset writes that may still fail for electrically hung buses.

## `sources/bpf-next/drivers/i2c/busses/i2c-ali1563.c`
Purpose: SMBus 2.0 host driver for the ALI 1563 southbridge, modeled more like Intel i801-style hardware than the older ALI variants. It supports quick/byte/word/block transactions, including a special block-transfer loop.

Important symbols: `ali1563_transaction()`, `ali1563_block_start()`, `ali1563_block()`, `ali1563_access()`, and singleton `ali1563_adapter`. Dependencies: PCI/ACPI resource setup, raw port I/O, I2C SMBus algorithm registration. Integration role: another legacy PCI SMBus backend selected by `CONFIG_I2C_ALI1563`. Risks/study notes: block transfers are staged byte-by-byte with repeated DONE polling; comments like “Do we need this?” on `HST_CNTL1_LAST` hint at subtle hardware semantics worth validating if behavior changes.

## `sources/bpf-next/drivers/i2c/busses/i2c-ali15x3.c`
Purpose: SMBus host driver for ALI M1541/M1543C/M1533-era southbridges. It handles optional forced base-address initialization, controller enabling, SMBus command setup, and polling completion.

Important symbols: `force_addr` module parameter, `ali15x3_setup()`, `ali15x3_transaction()`, `ali15x3_access()`, and singleton `ali15x3_adapter`. Dependencies: PCI config writes to unlock/set base registers, ACPI region checks, port I/O, I2C core. Integration role: older ALI SMBus support alongside the related `ali1535` and `ali1563` drivers. Risks/study notes: manual `force_addr` can override BIOS setup; the driver assumes only one controller instance; collision and no-response are collapsed into one status bit just like the 1535 variant.

## `sources/bpf-next/drivers/i2c/busses/i2c-altera.c`
Purpose: platform driver for Altera Soft IP I2C hardware. It programs timing registers from the peripheral clock, uses threaded IRQs plus FIFO servicing for transfers, and exposes a full master adapter.

Important symbols: `struct altr_i2c_dev`, IRQ helpers (`altr_i2c_isr_quick`, `altr_i2c_isr`), FIFO helpers, `altr_i2c_xfer_msg()`, and `altr_i2c_probe()`. Dependencies: MMIO resources, clock framework, firmware/device properties (`fifo-size`, `clock-frequency`), threaded IRQs, and I2C core APIs. Integration role: concrete SoC/platform host driver rather than a reusable algorithm helper. Risks/study notes: interrupt mask naming mixes ISR/ISER constants in places, but values are aligned; transfer completion relies on both completion timeout and post-finish idle polling, so failures can leave useful signals in `msg_err` vs core status.

## `sources/bpf-next/drivers/i2c/busses/i2c-amd-asf-plat.c`
Purpose: AMD Alert Standard Format platform driver layered on top of PIIX4-style SMBus hardware. It supports outbound block writes and inbound target/slave reception through ASF-specific registers, plus delayed-work processing of target data.

Important symbols: `struct amd_asf_dev`, `amd_asf_process_target()`, target setup helpers (`amd_asf_update_ioport_target`, `amd_asf_update_mmio_target`, `amd_asf_setup_target`), transfer path `amd_asf_xfer()`, and slave registration hooks. Dependencies: private `i2c-piix4.h` symbols such as `piix4_transaction()` and `sb800_mmio_cfg`, platform IO/MEM/IRQ resources, delayed work, and slave-event callbacks. Integration role: extends the PIIX4/SB800 family with ASF/MCTP-oriented master+target behavior rather than implementing a standalone controller. Risks/study notes: receive-side processing intentionally ignores `i2c_slave_event()` return values in workqueue context; read transfers are explicitly unsupported; the driver toggles shared MMIO/port state around each master transaction, so coupling to the underlying PIIX4 driver is strong.

## `sources/bpf-next/drivers/i2c/busses/i2c-amd-mp2-pci.c`
Purpose: PCI communication driver for AMD MP2 hardware. It owns the shared MMIO mailbox, IRQ handling, DMA vs inline payload selection, runtime PM setup, and callback registration for up to two logical buses.

Important symbols: `struct amd_mp2_dev`, mailbox helpers (`amd_mp2_cmd`, `amd_mp2_rw`, `amd_mp2_bus_enable_set`), event processing (`amd_mp2_process_event`), callback registry, and PCI probe/remove/PM methods. Dependencies: `i2c-amd-mp2.h`, PCI/MSI/MSI-X or shared IRQs, DMA mapping, and a paired platform driver that supplies per-bus adapters. Integration role: lower half of a split driver architecture; it is not itself an I2C adapter. Risks/study notes: a single `c2p_lock` serializes both buses because they share one outbound mailbox; unlock protection only warns on mismatched bus IDs; timeouts must explicitly clear `reqcmd` and release the mailbox lock.

## `sources/bpf-next/drivers/i2c/busses/i2c-amd-mp2-plat.c`
Purpose: per-bus platform-side adapter driver for AMD MP2. It discovers ACPI-described buses, binds them to the shared PCI backend, maps I2C messages to MP2 commands, handles completion waiting, and exposes a normal `struct i2c_adapter`.

Important symbols: `struct amd_i2c_dev`, DMA helpers, `i2c_amd_xfer_msg()`, `i2c_amd_check_cmd_completion()`, bus enable/disable helpers, ACPI speed mapping, and probe/remove. Dependencies: `i2c-amd-mp2.h`, ACPI UID and speed helpers, runtime PM wrappers from the PCI half, and I2C core registration. Integration role: upper half of the MP2 split driver; creates the actual Linux adapters bus 0/1. Risks/study notes: probe assumes a single MP2 PCI device system-wide and defers otherwise; messages larger than 32 bytes switch to DMA; remove path nulls `mp2_dev` under bus lock so in-flight users can fail safely instead of touching freed backend state.

## `sources/bpf-next/drivers/i2c/busses/i2c-amd-mp2.h`
Purpose: shared ABI-like header between the AMD MP2 PCI transport and platform adapter halves. It defines mailbox register offsets, command/event bit layouts, enums, shared context structs, and exported helper prototypes.

Important symbols: `union i2c_cmd_base`, `union i2c_event`, `struct amd_i2c_common`, `struct amd_mp2_dev`, speed/command/status enums, and inline runtime-PM helpers. Integration role: this is the contract layer for the split-driver design; mismatches here would break both sides. Risks/study notes: command/event layouts are bitfield-based, so compiler/ABI assumptions matter; `i2c_none` is `-1` and stored in an enum-typed field, which is valid C but worth noting when tracing state.

## `sources/bpf-next/drivers/i2c/busses/i2c-amd756.c`
Purpose: SMBus host driver for AMD756/766/768/8111-first-interface and NVIDIA nForce variants. It uses global enable/status registers, port-based polling, and a singleton adapter.

Important symbols: `amd756_transaction()`, `amd756_access()`, chip ID table with `driver_data`, and shared global `amd756_ioport`. Dependencies: PCI probing, ACPI region conflict checks, port I/O, SMBus emulation via `smbus_xfer`. Integration role: legacy PCI SMBus support covering several closely related chipsets from one codepath. Risks/study notes: only one device is supported; function-number checks differentiate AMD vs nForce probing; timeout recovery sends an abort and returns `-EIO`, so callers lose finer-grained failure cause after abort.

## `sources/bpf-next/drivers/i2c/busses/i2c-amd8111.c`
Purpose: SMBus 2.0 driver for AMD-8111 IO-Hub using the ACPI EC register model. It reads/writes embedded-controller registers to issue SMBus protocols including PEC, process calls, and I2C block transactions.

Important symbols: `struct amd_smbus`, EC access helpers (`amd_ec_wait_*`, `amd_ec_read`, `amd_ec_write`), `amd8111_access()`, and feature set `amd8111_func()`. Dependencies: PCI BAR0 I/O resource, ACPI resource conflict checks, port I/O, and I2C core. Integration role: distinct from the AMD756-style host path even though both target AMD chipsets; this one tunnels through EC-defined registers. Risks/study notes: completion polling is shallow (udelay then msleep then fail), errors collapse to `-EIO` once status bits indicate failure, and protocol support is broad enough that this file is a good reference for EC-mode SMBus behavior.

## `sources/bpf-next/drivers/i2c/busses/i2c-aspeed.c`
Purpose: full-featured Aspeed I2C bus driver for AST24xx/25xx/26xx. It supports master transfers, optional slave mode, interrupt-driven state machines, bus recovery, reset/timing setup, and OF-based instantiation.

Important symbols: `struct aspeed_i2c_bus`, master/slave state enums, `aspeed_i2c_master_irq()`, optional `aspeed_i2c_slave_irq()`, recovery/reset helpers, clock-divider calculation helpers, and `aspeed_i2c_probe_bus()`. Dependencies: MMIO, reset controller, parent clock rate, OF match data for generation-specific timing, completion/spinlock synchronization, and I2C core slave/master APIs. Integration role: substantial SoC controller implementation rather than a thin wrapper; it directly models hardware state transitions and exposes both master and slave operations. Risks/study notes: master and slave IRQ handling can interleave, including a `MASTER_PENDING` state to defer master commands during slave activity; timeout handling may reset hardware; divider computation clamps when requested frequency exceeds hardware range, which can silently alter actual bus timing.

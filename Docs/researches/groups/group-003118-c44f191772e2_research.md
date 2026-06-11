## `sources/bpf-next/drivers/pwm/pwm-vt8500.c`
- Purpose: Linux PWM driver for VIA/Wondermedia VT8500-class hardware; exposes 2 implemented channels even though the register block reserves space for 4.
- Important symbols: register macros `REG_CTRL/SCALAR/PERIOD/DUTY/STATUS`, control bits like `CTRL_ENABLE`, `CTRL_INVERT`, `CTRL_AUTOLOAD`, and status bits used by `vt8500_pwm_busy_wait()`.
- Dependencies/integration: platform driver bound by `compatible = "via,vt8500-pwm"`, uses `devm_pwmchip_alloc/add`, MMIO resource mapping, and a prepared clock from the common clock framework.
- Risks/study notes: `->apply()` always reconfigures period/duty before enabling because cached PWM state may not match hardware; clock lifetime is asymmetric (`enable` leaves clock on until `disable`), and status polling is a busy wait with only a warning on timeout.

## `sources/bpf-next/drivers/pwm/pwm-xilinx.c`
- Purpose: PWM implementation on top of the Xilinx AXI Timer IP using two timer channels as one PWM generator.
- Important symbols: helper conversions `xilinx_timer_tlr_cycles()` and `xilinx_timer_get_period()`, enable-state detection via `xilinx_timer_pwm_enabled()`, and `TCSR_PWM_{SET,CLEAR,MASK}` describing the supported timer mode.
- Dependencies/integration: relies on `clocksource/timer-xilinx.h` register definitions, `regmap` MMIO access, DT properties `#pwm-cells`, `xlnx,one-timer-only`, `xlnx,count-width`, and an enabled exclusive clock `s_axi_aclk`.
- Risks/study notes: file header documents known hardware/driver limits: possible one-cycle glitch when updating duty and period together, no true 100% duty cycle, normal polarity only, and forced-low disabled output; `get_state()` maps the hardware’s “period == duty” case back to 0% duty.

## `sources/bpf-next/drivers/pwm/pwm_th1520.rs`
- Purpose: Rust PWM driver for the T-HEAD TH1520 controller, using the Rust kernel PWM abstractions and a waveform-to-hardware translation model.
- Important symbols: `Th1520WfHw` as the hardware waveform representation, register helpers `th1520_pwm_ctrl/per/fp`, control bits `TH1520_PWM_START/CFG_UPDATE/CONTINUOUS_MODE/FPOUT`, and conversion helpers `ns_to_cycles()` / `cycles_to_ns()`.
- Dependencies/integration: platform/of driver for `thead,th1520-pwm`, allocates an `IoMem<0xB0>` region and clock resource, then registers a `pwm::Chip` with `TH1520_MAX_PWM_NUM = 6`; disable is represented by writing duty cycle zero instead of clearing start.
- Risks/study notes: inversion is inferred from waveform offset semantics rather than a direct polarity API; clock-rate exclusivity is explicitly missing in Rust today; probe rejects zero-rate and >1 GHz clocks, and write ordering matters because `START` must be written separately only on first enable.

## `sources/bpf-next/drivers/rapidio/Kconfig`
- Purpose: top-level Kconfig entry for the RapidIO subsystem and its optional features.
- Important symbols/config: `RAPIDIO` main tristate gate; options for discovery timeout, RX/TX port enabling, DMA engine support, debug logging, basic enumeration, channelized messaging, and `/dev` mport exposure.
- Dependencies/integration: `RAPIDIO` depends on `HAVE_RAPIDIO || PCI`; `RAPIDIO_DMA_ENGINE` additionally depends on `DMADEVICES` and selects `DMA_ENGINE`; pulls in subordinate configs from `drivers/rapidio/devices` and `drivers/rapidio/switches`.
- Risks/study notes: config choices materially change userspace/API surface and transport behavior; `RAPIDIO_ENABLE_RX_TX_PORTS` is notable because help text says the spec-recommended default is disabled.

## `sources/bpf-next/drivers/rapidio/Makefile`
- Purpose: build wiring for the RapidIO core and optional subcomponents.
- Important symbols/config: core object `rapidio.o` is composed from `rio.o rio-access.o rio-driver.o rio-sysfs.o`; optional objects include `rio-scan.o` and `rio_cm.o`.
- Dependencies/integration: always descends into `switches/` and `devices/` when `CONFIG_RAPIDIO` is enabled; debug builds add `-DDEBUG` via `subdir-ccflags-$(CONFIG_RAPIDIO_DEBUG)`.
- Risks/study notes: `DEBUG` here affects many files’ macro-controlled logging paths, including user-visible module params in some drivers.

## `sources/bpf-next/drivers/rapidio/devices/Kconfig`
- Purpose: device-driver-specific RapidIO Kconfig entries.
- Important symbols/config: `RAPIDIO_TSI721` tristate enables the IDT Tsi721 PCIe-to-SRIO controller driver.
- Dependencies/integration: requires both `RAPIDIO` and `PCIEPORTBUS`; default is off.
- Risks/study notes: this file is intentionally narrow; most optional functionality for Tsi721 is controlled indirectly by top-level `RAPIDIO_DMA_ENGINE` and `RAPIDIO_MPORT_CDEV`.

## `sources/bpf-next/drivers/rapidio/devices/Makefile`
- Purpose: build wiring for RapidIO device drivers and userspace-facing helpers.
- Important symbols/config: `tsi721_mport.o` is built from `tsi721.o`, with `tsi721_dma.o` added only when `CONFIG_RAPIDIO_DMA_ENGINE`; `rio_mport_cdev.o` is built under `CONFIG_RAPIDIO_MPORT_CDEV`.
- Dependencies/integration: separates controller support from the generic mport character device.
- Risks/study notes: the Tsi721 feature set is split across compilation units, so behavior in `tsi721.c` depends on whether DMA-engine support is compiled in.

## `sources/bpf-next/drivers/rapidio/devices/rio_mport_cdev.c`
- Purpose: generic `/dev/rio_mport*` character-device layer exposing maintenance transactions, mappings, doorbells, port-writes, DMA transfers, and dynamic device add/remove to userspace.
- Important symbols: `mport_dev` is the per-master-port device state; `mport_cdev_priv` is per-open-file state; `rio_mport_mapping` tracks inbound/outbound/DMA mappings with `kref`; many IOCTL handlers dispatch from `mport_cdev_ioctl()`.
- Dependencies/integration: sits atop the RapidIO core (`rio_mport`, `rio_ops`) and optionally DMAengine; registers as a `class_interface` on `rio_mport_class`, so mport char devices appear automatically as RapidIO master ports register.
- Risks/study notes: heavy concurrency surface with mutexes, spinlocks, waitqueues, kfifo, async signal delivery, and optional DMA completions; mapping lifetime is shared across `mmap()` and file ownership via `kref`; user-controlled DMA and config-space access make validation paths especially important.

## `sources/bpf-next/drivers/rapidio/devices/tsi721.c`
- Purpose: primary driver for the IDT Tsi721 PCIe-to-SRIO bridge, implementing the `rio_ops` backend plus IRQ, doorbell, port-write, messaging, mapping-window, and maintenance-DMA control.
- Important symbols: `tsi721_rio_ops` wires local/remote config access, doorbells, mailboxes, inbound/outbound mapping, port-write enable, and mport query; `tsi721_setup_mport()` registers the RapidIO master port after PCI/MMIO/IRQ setup.
- Dependencies/integration: PCI driver for `PCI_DEVICE_ID_TSI721`; depends on large register interface from `tsi721.h`, optional MSI/MSI-X support, optional DMA-engine registration in `tsi721_register_dma()`, and interacts with the RapidIO core through `rio_register_mport()`.
- Risks/study notes: substantial hardware sequencing and resource management complexity: BAR validation, DMA descriptor rings, workqueues for inbound doorbells/port-writes, dynamic mailbox IRQ registration, and window overlap handling; many paths assume exact device semantics and use polling/reinit on abort/error.

## `sources/bpf-next/drivers/rapidio/devices/tsi721.h`
- Purpose: register map, bit definitions, descriptor layouts, queue/ring structs, and private driver state for the Tsi721 driver family.
- Important symbols: hundreds of `TSI721_*` register macros, descriptor structs `tsi721_dma_desc`, `tsi721_imsg_desc`, `tsi721_omsg_desc`, runtime state structs like `tsi721_device`, `tsi721_bdma_chan`, `tsi721_imsg_ring`, and `tsi721_ob_win`.
- Dependencies/integration: shared by `tsi721.c` and `tsi721_dma.c`; also declares DMA helper entry points gated by `CONFIG_RAPIDIO_DMA_ENGINE`.
- Risks/study notes: this header encodes ABI-like hardware details, including alignment requirements (`__aligned(16/32/64)`), descriptor formats, MSI-X vector numbering, and queue sizing rules; understanding it is prerequisite for reading the driver logic.

## `sources/bpf-next/drivers/rapidio/devices/tsi721_dma.c`
- Purpose: DMAengine adapter for Tsi721 block DMA channels, enabling RapidIO data transfers through the generic Linux DMAengine API.
- Important symbols: per-channel state `tsi721_bdma_chan`, per-transfer state `tsi721_tx_desc`, channel init/free routines, `tsi721_prep_rio_sg()`, `tsi721_tx_submit()`, tasklet-based completion/error handler `tsi721_dma_tasklet()`, and registration helpers `tsi721_register_dma()` / `tsi721_unregister_dma()`.
- Dependencies/integration: plugs into `mport->dma`, uses the Tsi721 register/descriptor definitions from `tsi721.h`, and is consumed both by kernel DMAengine clients and by `rio_mport_cdev` when `CONFIG_RAPIDIO_DMA_ENGINE` is enabled.
- Risks/study notes: descriptor-ring bookkeeping is subtle (`wr_count`, `wr_count_next`, `sts_rdptr`, link descriptor wrap); transfer assembly merges contiguous SG entries, error recovery reinitializes channels on abort, and shutdown paths must synchronize IRQs/tasklets before freeing DMA memory.

## `sources/bpf-next/drivers/rapidio/rio-access.c`
- Purpose: thin exported wrappers for local and remote RapidIO configuration-space reads/writes plus doorbell send.
- Important symbols: macro-generated `__rio_local_read/write_config_{8,16,32}` and `rio_mport_read/write_config_{8,16,32}`, with alignment checks (`RIO_16_BAD`, `RIO_32_BAD`) before delegating to `rio_mport->ops`.
- Dependencies/integration: central glue between generic RapidIO callers and controller-specific `rio_ops` implementations such as Tsi721.
- Risks/study notes: logic is intentionally minimal; correctness depends almost entirely on the underlying `rio_ops` methods, but alignment validation here is a hard API contract.

## `sources/bpf-next/drivers/rapidio/rio-driver.c`
- Purpose: RapidIO bus/driver core glue for matching devices to drivers, probing/removal/shutdown, uevents, and bus/class registration.
- Important symbols: `rio_match_device()`, `rio_device_probe/remove/shutdown()`, exported refcount helpers `rio_dev_get/put()`, `rio_register_driver()/rio_unregister_driver()`, `rio_mport_class`, and `rio_bus_type`.
- Dependencies/integration: underpins the whole RapidIO subsystem by registering `rio_bus_type` and `rio_mport_class` at `postcore_initcall`; device objects created elsewhere attach through `rio_attach_device()`.
- Risks/study notes: ownership/refcount flow matters: probe takes a device reference before calling driver `probe`, remove clears `rdev->driver` then drops the reference; bus matching uses both vendor/device and assembly IDs, and uevents publish the RapidIO modalias used for module autoloading.

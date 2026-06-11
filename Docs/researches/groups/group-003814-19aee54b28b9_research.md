## `sources/bpf-next/include/linux/soc/ti/ti_sci_protocol.h`
Defines the client-facing TI SCI protocol ABI: a `ti_sci_handle` bundles firmware `version` plus large vtables (`ti_sci_ops`) for SoC reboot, device/clock/power management, resource management, IRQ routing, ring/PSI-L/UDMAP configuration, and processor control. Key data carriers are `ti_sci_resource_desc`, `ti_sci_msg_rm_ring_cfg`, and the UDMAP config structs whose `valid_params` bitmasks gate which register fields firmware should honor. Integration is through `ti_sci_get_handle*()` and optional resource helpers behind `CONFIG_TI_SCI_PROTOCOL`; the `#else` stubs deliberately fail with `-EINVAL`/`ERR_PTR`. Main risks are ABI drift and caller misuse: many comments stress that usage counts must be balanced by clients, there is no internal refcounting for device/clock acquisition, and the valid-bit protocol means partially initialized config structs can silently misprogram firmware-visible state.

## `sources/bpf-next/include/linux/sock_diag.h`
Declares the socket diagnostic registration surface used by protocol-specific diag modules. `sock_diag_handler` provides `dump`, `get_info`, and `destroy` hooks keyed by address family, while `sock_diag_inet_compat` is a separate compat path for legacy inet handlers. Inline helpers derive netlink destroy multicast groups from `sk_family/sk_type/sk_protocol` and check listener presence before broadcasting. Study point: the cookie helpers (`sock_gen_cookie`, `sock_diag_check_cookie`, `sock_diag_save_cookie`) are part of identity validation, and `sock_gen_cookie()` wraps `__sock_gen_cookie()` with preemption disable/enable to stabilize per-socket state during generation.

## `sources/bpf-next/include/linux/socket.h`
Core in-kernel socket API header defining generic address/message/control-message types and the syscall/helper prototypes layered around them. Important structures are `sockaddr_unsized` for callbacks with variable-length addresses, `msghdr`/`user_msghdr`/`mmsghdr` for sendmsg/recvmsg paths, and `cmsghdr` plus `CMSG_*` macros for ancillary data walking. It also centralizes AF/PF family numbers, `MSG_*` flags, `SOL_*` levels, and prototypes for `__sys_socket*`, `__sys_sendmsg*`, `__sys_recvmsg*`, bind/connect/listen/accept helpers. Risks/study notes: ancillary parsing is subtle, and the comments around `__cmsg_nxthdr()` are explicit that callers must still validate `cmsg_len` against `msg_controllen` before touching payload data.

## `sources/bpf-next/include/linux/sockptr.h`
Introduces `sockptr_t`, a tagged “universal pointer” that may reference user or kernel memory, allowing common socket-option and socket-API helpers to avoid open-coded address-space branching. The main API is copy helpers (`copy_from_sockptr*`, `copy_to_sockptr*`, `copy_struct_from_sockptr`, `copy_safe_from_sockptr`), duplication helpers (`memdup_sockptr*`), string copy, and zero-checking. Dependencies are `slab.h` and `uaccess.h`; user copies propagate `copy_from_user`/`copy_to_user` semantics while kernel copies fall back to `memcpy`. The main risk is unsafe size handling: the header marks raw `copy_from_sockptr()` deprecated because callers must validate user-provided lengths first, and `copy_struct_from_sockptr()` explicitly enforces “trailing bytes must be zero” for forward/backward compatible struct copying.

## `sources/bpf-next/include/linux/softirq.h`
This file is only a wrapper include of `<linux/interrupt.h>`, effectively providing a compatibility/aggregation entry point rather than its own API. There are no symbols declared here, so any softirq-relevant semantics live in the included interrupt header. Study note: if code includes `softirq.h`, this subset gives no local definitions to inspect.

## `sources/bpf-next/include/linux/sonet.h`
Small kernel/private SONET support header pairing the UAPI SONET stats layout with kernel `atomic_t` storage. `struct k_sonet_stats` is generated from `__SONET_ITEMS`, and the exported helpers copy or subtract kernel atomic counters into user-facing `struct sonet_stats`. Integration is straightforward: drivers accumulate in `k_sonet_stats`, then convert when servicing ioctl or reporting paths. Risk is mostly macro-coupling: this header depends on `__SONET_ITEMS` from the UAPI side to keep kernel and userspace layouts aligned.

## `sources/bpf-next/include/linux/sonypi.h`
Legacy Sony VAIO `sonypi` glue header, mostly exposing command numbers used only between the `sonypi` driver and V4L camera support. Nearly all constants are camera-control selectors, many marked obsolete (`GET*` variants), suggesting write-oriented compatibility maintenance more than active feature design. Integration role is narrow: board/driver code can issue these numeric commands without depending on internal driver headers. Study note: this is effectively an ABI constants file; there is no type safety or validation here.

## `sources/bpf-next/include/linux/sort.h`
Public prototypes for the kernel’s generic sorting helpers. It provides `sort_r()`/`sort()` and nonatomic variants that periodically call `cond_resched()`, plus the small `cmp_int(l, r)` three-way comparison macro. Dependencies are comparator/swap typedefs from `linux/types.h`. Integration role is utility-level: users provide element count/size and comparison functions, with nonatomic variants intended for large sorts in sleepable contexts to avoid long non-preemptible CPU occupation.

## `sources/bpf-next/include/linux/sound.h`
Thin OSS-era sound core registration header. It declares registration and unregistration helpers for “special”, mixer, and DSP device nodes keyed by unit/device number, operating on `struct file_operations`. Integration role is board/driver plumbing for legacy sound drivers that publish misc-style sound endpoints. Risk/study note: this is legacy kernel API surface with no type-level namespace isolation beyond device class and minor numbering.

## `sources/bpf-next/include/linux/soundcard.h`
Compatibility header layering endianness-sensitive aliases on top of `uapi/linux/soundcard.h`. Its only local behavior is mapping `AFMT_S16_NE` to BE or LE based on compile-time byte order, erroring out if endianness is unknown. Integration is purely compile-time ABI convenience for old OSS sound code. Risk is minimal; the main thing to remember is that this header intentionally preserves historical userspace naming.

## `sources/bpf-next/include/linux/soundwire/sdw.h`
This is the primary in-kernel SoundWire core API: it defines bus/slave/master property models, stream/runtime objects, driver callback tables, and most controller/slave management entry points. Important structures include `sdw_slave_prop`, `sdw_master_prop`, `sdw_slave`, `sdw_bus`, `sdw_master_ops`, `sdw_master_port_ops`, and `sdw_stream_runtime`; the header also encodes MIPI ID extraction macros, stream state enums, lane/port limits, and many behavioral flags/quirks. Integration role is broad: controller drivers populate `sdw_bus` and master ops, codec/peripheral drivers register `sdw_driver` plus `sdw_slave_ops`, and stream orchestration uses the stream add/prepare/enable APIs. Risks are concurrency and state-machine related: completions, mutexes, per-port readiness, clock-stop handling, bank switching, and CONFIG-gated stubs mean callers must respect sequencing and be prepared for disabled-API failure paths.

## `sources/bpf-next/include/linux/soundwire/sdw_amd.h`
AMD-specific SoundWire controller-facing definitions layered on top of the generic SDW core. It defines AMD power-management quirks (`AMD_SDW_CLK_STOP_MODE`, `AMD_SDW_POWER_OFF_MODE`), ACP revision IDs, per-link platform data (`acp_sdw_pdata`), manager runtime state (`amd_sdw_manager`), ACPI discovery (`sdw_amd_acpi_info`), multi-link context (`sdw_amd_ctx`), and the probe/exit/scan entry points. Integration role is controller-driver glue between ACP hardware resources, ACPI topology, and the generic `sdw_bus`. Study notes: `amd_sdw_manager` embeds `struct sdw_bus`, so controller code likely treats the generic bus as a subobject; power-mode flags matter because one path implies full reset/re-enumeration and loss of in-band wake support.

## `sources/bpf-next/include/linux/soundwire/sdw_intel.h`
Intel-specific SoundWire header combining large SHIM/ALH/ACE register definitions with controller integration structures and callbacks. Important pieces are the hardware register macros, DSP-facing callback structs (`sdw_intel_ops`, `sdw_intel_hw_ops`), resource/context carriers (`sdw_intel_res`, `sdw_intel_ctx`), ACPI discovery info, and clock-stop quirk flags. Integration role is multi-stage: ACPI scan first, resource/context allocation next, then startup/interrupt handling coordinated with DSP/HDaudio subsystems. Risks/study notes: register spaces differ between cAVS/ACE generations, there is shared-SHIM locking (`shim_lock`, `eml_lock`), and multiple clock-stop/reset quirks can radically change suspend/resume semantics.

## `sources/bpf-next/include/linux/soundwire/sdw_registers.h`
Pure register/bitfield definition header for MIPI SoundWire 1.2 and SDCA address encoding. It maps SCP/DP0/DPn register offsets, interrupt/status bits, banked register offsets, PHY control bits, and the SDCA control-address construction/extraction macros like `SDW_SDCA_CTL()` and `SDW_SDCA_VALID_CTL()`. Integration role is low-level programming support for both controller and slave drivers implementing the abstractions from `sdw.h`. Main study note is banking and aliasing: several “INT” and “STATUS” or “CTRL” and “STAT” registers share addresses, so caller access mode matters even when the macro names differ.

## `sources/bpf-next/include/linux/soundwire/sdw_type.h`
Defines the Linux device-model glue for SoundWire: exported bus/device types, slave-type predicate, driver registration wrappers, and uevent support. `drv_to_sdw_driver`, `sdw_register_driver`, and `module_sdw_driver()` make SoundWire peripheral drivers look like standard bus drivers while still routing through SDW-specific registration. Integration role is with the driver core rather than the wire protocol. Risk is low; the key dependency is that `struct sdw_driver` from `sdw.h` is the container behind `device_driver`.

## `sources/bpf-next/include/linux/spi/ad7877.h`
Platform-data header for the AD7877 touchscreen controller. `struct ad7877_platform_data` captures electrical/timing calibration: model, Vref delay, plate resistances, min/max axes and pressure, acquisition timing knobs, averaging, and pen-down conversion interval. Integration role is board-specific static configuration passed through `spi_device.dev.platform_data`. Study note: all fields are raw policy inputs; no validation or unit conversion is provided here.

## `sources/bpf-next/include/linux/spi/ads7846.h`
Platform-data contract for ADS7843/45/46/7873 touchscreen drivers. It extends the AD7877-style board calibration with Vref millivolts, `keep_vref_on`, `swap_xy`, settle/recheck delays, debounce controls, optional `get_pendown_state`/`wait_for_sync` hooks, wakeup support, and IRQ flags. Integration role is the same board-glue path through SPI device registration. Risk is calibration sensitivity: wrong debounce/timing or pendown hooks directly affect false-touch/latency behavior, and the comments indicate some parameters depend on board analog characteristics.

## `sources/bpf-next/include/linux/spi/altera.h`
Defines Altera SPI controller platform data plus a small runtime context shared with the driver implementation. `altera_spi_platform_data` describes controller capabilities and predeclared board devices; `struct altera_spi` holds IRQ state, transfer counters, buffers, `regmap`, register offset, and device pointer. Exported helpers are `altera_spi_irq()` and `altera_spi_init_host()`. Integration role is controller-driver internal API with optional static child-device provisioning. Risk/study note: transfer state is mutable and central; callers/interrupt code must keep `len/count/bytes_per_word/tx/rx` synchronized with hardware progress.

## `sources/bpf-next/include/linux/spi/at73c213.h`
Board-specific wiring description for the AT73C213 audio DAC. `struct at73c213_board_info` links the DAC to an SSC controller ID, an external master clock, and a 32-byte short name exposed to userspace tooling. Integration role is classic board file / platform-data setup. The main study point is that this header expresses topology, not runtime protocol behavior.

## `sources/bpf-next/include/linux/spi/corgi_lcd.h`
Platform-data header for the Corgi LCD/backlight support. It defines QVGA/VGA mode constants, `struct corgi_lcd_platform_data` with intensity defaults and callback hooks, and an external `corgi_lcd_limit_intensity()` control. Integration role is board-specific LCD policy and notification glue. Risk is simple but real: intensity limiting is split between static fields and runtime callback behavior, so mismatches can cause user-visible brightness inconsistencies.

## `sources/bpf-next/include/linux/spi/ds1305.h`
One-time configuration data for DS1305/DS1306 RTC chips. `struct ds1305_platform_data` carries trickle-charge bitfields, a DS1306 discriminator, and an optional 1 Hz output enable. Integration is via `spi_board_info.platform_data` so the driver can reinitialize chips after power loss or first boot. Study note: the trickle-charge constants are intentionally raw bit encodings, including the required `DS1305_TRICKLE_MAGIC`.

## `sources/bpf-next/include/linux/spi/eeprom.h`
Platform-data description for SPI EEPROMs handled by the `at25` driver. `struct spi_eeprom` gives byte length, short name, write page size, and protocol flags covering address width, read-only mode, and the “instruction bit 3 is extra address bit” quirk. Integration role is static chip description when JEDEC/self-discovery is insufficient. Risk is correctness of these flags: misdeclaring address width or the bit-3 quirk would corrupt addressing across large regions.

## `sources/bpf-next/include/linux/spi/flash.h`
Minimal board data for SPI flash devices, mostly legacy/static partitioning support. `struct flash_platform_data` provides an optional name, MTD partition table, partition count, and an optional flash type string for parts that cannot be auto-identified. Integration role is board-file assistance for MTD/SPI flash drivers. Study note: comments warn that DataFlash geometries are not power-of-two, so partition alignment assumptions matter.

## `sources/bpf-next/include/linux/spi/libertas_spi.h`
Board-specific glue for the `libertas_spi` WLAN driver. `struct libertas_spi_platform_data` selects one of two SPI read methods via `use_dummy_writes` and offers optional setup/teardown callbacks around device bring-up. Integration role is protocol-driver specific platform data. Risk is functional sensitivity to bus speed and controller behavior, explicitly called out in the comment describing when dummy writes may or may not work.

## `sources/bpf-next/include/linux/spi/max7301.h`
Shared definitions for MAX7301 GPIO expander support. `struct max7301` is a runtime object with cached port configuration, output/pullup state, embedded `gpio_chip`, device pointer, and abstracted `read`/`write` callbacks; `max7301_platform_data` supplies base GPIO number and initial pullup mask. Exported helpers `__max730x_probe()`/`__max730x_remove()` suggest reuse across bus frontends. Risk/study note: the cache is important because some registers require read-modify-write, so stale cache state would directly misconfigure GPIO lines.

## `sources/bpf-next/include/linux/spi/mc33880.h`
Very small platform-data header for MC33880 GPIO support. It only declares `struct mc33880_platform_data { unsigned base; }`, so the integration role is just assigning the first GPIO number in the system namespace. There is no policy or protocol logic here.

## `sources/bpf-next/include/linux/spi/mmc_spi.h`
Glue between the MMC core and SPI-hosted MMC/SD slots. `struct mmc_spi_platform_data` provides slot init/exit callbacks, capability bitmasks, debounce and power-up delays, OCR mask, and a `setpower()` hook; helpers acquire/release this pdata from a `spi_device`. Integration role is board-specific slot management rather than generic SPI transfer logic. Risk is lifecycle coupling: init wires card-detect IRQ behavior, while power and debounce parameters affect card enumeration reliability.

## `sources/bpf-next/include/linux/spi/mxs-spi.h`
Low-level register definitions and small runtime context for Freescale i.MX23/i.MX28 SSP-based SPI/MMC hardware. It defines a large set of register offsets/bitfields, the `mxs_ssp` context (MMIO base, clock, DMA channel, PIO words, SoC variant), and `mxs_ssp_set_clk_rate()`. Integration role is controller-driver internal hardware programming support. Study note: many register offsets depend on `ssp_is_old(host)`, so the `devid` field is semantically critical and mistakes will target the wrong address layout.

## `sources/bpf-next/include/linux/spi/offload/consumer.h`
Consumer-side API for the SPI offload subsystem. It lets clients acquire an offload instance (`devm_spi_offload_get`), request/enable/disable triggers, and request TX/RX DMA channels associated with streaming offload paths. Integration role is for SPI peripheral drivers that want controller-provided autonomous transfer support. Risks are capability matching and trigger validation: consumers must request offload/trigger types that the provider actually advertises.

## `sources/bpf-next/include/linux/spi/offload/provider.h`
Provider-side SPI offload API. It offers `devm_spi_offload_alloc()`, a trigger-registration path, and the trigger ops table used to match/request/validate/enable/disable provider-defined trigger sources. `spi_offload_trigger_info` binds a provider `fwnode`, callback table, and private state. Integration role is for SPI controller drivers exposing hardware offload capabilities to consumers. Study note: matching is fwnode-based and argument-driven, so provider implementations own policy for when a trigger instance can satisfy a consumer request.

## `sources/bpf-next/include/linux/spi/offload/types.h`
Common SPI offload type system shared by consumers and providers. It defines transfer flags, capability flags, `spi_offload_config`, `spi_offload`, trigger types/config unions, and provider callback hooks in `spi_offload_ops`. Integration role is to make offload discovery and operation controller-agnostic. Risk/study note: offload behavior is intentionally feature-bit based; consumers must not assume trigger/static-data/DMA-stream support without checking capability flags.

## `sources/bpf-next/include/linux/spi/sh_hspi.h`
Placeholder platform-data header for SH HSPI. `struct sh_hspi_info` is empty, so the existence of this header is primarily ABI/source compatibility for driver includes. There are no local symbols or semantics beyond the include guard.

## `sources/bpf-next/include/linux/spi/sh_msiof.h`
Register and bitfield header for Renesas SH/MSIOF SPI hardware plus small configuration data. It maps transmit/receive mode, clock, control, FIFO, status, and interrupt registers; defines lots of field encodings with `GENMASK/BIT`; and declares `struct sh_msiof_spi_info` for FIFO overrides, chip selects, DMA IDs, mode, and timing delays. Integration role is controller-driver hardware programming. Risk is configuration density: clock polarity/edge, sync mode, FIFO watermark, and DMA parameters all live in raw fields, so incorrect composition can easily create protocol or framing bugs.

## `sources/bpf-next/include/linux/spi/spi-fsl-dspi.h`
Small platform-data header for Freescale DSPI. `struct fsl_dspi_platform_data` exposes bus number, chip-select count, and two delay parameters (`sck_cs_delay`, `cs_sck_delay`). Integration role is static controller configuration supplied by platform code. Study note: delays are controller-specific timing policy; the header does not define units or validation behavior.

## `sources/bpf-next/include/linux/spi/spi-mem.h`
High-level SPI memory framework API for flash-like devices and capable controllers. It defines declarative operation builders/macros (`SPI_MEM_OP_*`), `struct spi_mem_op`, direct-mapping descriptors, controller mem-op hooks (`spi_controller_mem_ops`), controller capability bits, and the `spi_mem_driver` wrapper over `spi_driver`. Integration role is to separate memory-style transactions from generic transfer lists so QSPI/OSPI controllers can optimize or map them directly. Risks/study notes: op description is subtle across STR/DTR, bus widths, dummy cycles, and per-op frequency limits; also there is an apparent duplicate definition of `SPI_MEM_DTR_OP_RPT_ADDR`, which matters if auditing for header hygiene or macro collision behavior.

## `sources/bpf-next/include/linux/spi/spi.h`
Primary kernel SPI core header defining the controller/device/message/transfer model, driver registration API, statistics, synchronous/asynchronous helpers, board-info registration, and many controller hooks. Critical structures are `spi_device`, `spi_driver`, `spi_controller`, `spi_transfer`, and `spi_message`; the header also exposes offload and SPI-mem integration points, queueing/pump state, DMA helpers, chip-select plumbing, and convenience wrappers like `spi_write`, `spi_read`, and `spi_w8r*`. Integration role is the central contract between SPI core, controller drivers, and protocol drivers. Main risks are lifecycle and concurrency complexity: message ownership, queue fast paths, DMA mapping, chip-select timing, target mode, multi-lane flags, and transfer completion contracts are all encoded here, so controller implementations must precisely honor callback return semantics and finalize APIs.

## `sources/bpf-next/include/linux/spi/spi_bitbang.h`
Support layer for software/bitbanged SPI controllers. `struct spi_bitbang` stores controller hooks for per-transfer setup, chip select toggling, line direction, word-level shift functions indexed by mode, and optional transfer-buffer/DMA handling; helpers start/init/stop the queue and provide default setup paths. Integration role is to let simple GPIO or custom shift-register drivers plug into the generic SPI core with minimal boilerplate. Risk/study note: correctness depends on mode-indexed `txrx_word[]` behavior and chip-select discipline, since timing is entirely software-driven.

## `sources/bpf-next/include/linux/spi/spi_gpio.h`
Platform-data header for the `spi_gpio` bitbanged host. It only defines `struct spi_gpio_platform_data { u16 num_chipselect; }` and documents the expected platform-device naming and ID convention. Integration role is board setup for a GPIO-backed SPI master. No runtime logic is present here.

## `sources/bpf-next/include/linux/spi/spi_oc_tiny.h`
Platform-data header for the OpenCores tiny SPI controller. `struct tiny_spi_platform_data` exposes input clock frequency and baud-divider width, used when the divider is programmable. Integration role is static controller characterization from board/platform code. The semantics are intentionally narrow.

## `sources/bpf-next/include/linux/spi/tdo24m.h`
Tiny platform-data header for TDO24M/TDO35S display support. It defines the `tdo24m_model` enum and a single-field `tdo24m_platform_data` selecting the model. Integration role is identifying device variant to the driver; there is no additional policy encoded here.

## `sources/bpf-next/include/linux/spi/tle62x0.h`
Minimal platform glue for Infineon TLE62x0 chips. `struct tle62x0_pdata` contains an initial output state and GPIO count. Integration is straightforward board-specific driver configuration. Risk is entirely in caller-supplied values since the header offers no bounds or validity constraints.

## `sources/bpf-next/include/linux/spi/xilinx_spi.h`
Platform-data header for the Xilinx SPI driver. `struct xspi_platform_data` supports static child-device enumeration, chip-select count, bits-per-word, and a `force_irq` flag that appears to force QSPI transaction requirements. Integration role is controller and child-device setup from platform code. Study note: `force_irq` is the only nontrivial policy bit and likely changes transfer/interrupt handling expectations outside this header.

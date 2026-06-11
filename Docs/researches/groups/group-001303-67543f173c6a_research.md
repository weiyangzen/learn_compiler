## `sources/bpf-next/drivers/fpga/tests/fpga-bridge-test.c`
- Purpose: KUnit coverage for FPGA bridge core APIs: registration, exclusive `fpga_bridge_get()`, enable/disable ops, and list helpers.
- Important symbols: `bridge_stats` tracks only `enable`; `bridge_ctx` stores test-owned `device`/`fpga_bridge`; `fake_bridge_ops.enable_set = op_enable_set`; `register_test_bridge()` centralizes setup and cleanup via `kunit_add_action_or_reset()`.
- Dependencies/integration: exercises `<linux/fpga/fpga-bridge.h>` against KUnit device helpers; uses list APIs indirectly through `fpga_bridge_get_to_list()` and `fpga_bridges_*()`.
- Risks: tests only the success path and a single fake op; no negative-path coverage for registration failure, list ordering edge cases, or bridge op failures. `fpga_bridge_test_get()` assumes the second `get` returns `-EBUSY`, so it is tightly coupled to core exclusivity semantics.
- Study notes: useful as a minimal contract for bridge ownership and list lifecycle. The fake bridge stores stats in `bridge->priv`, which mirrors how real drivers hang bridge state off the core object.

## `sources/bpf-next/drivers/fpga/tests/fpga-mgr-test.c`
- Purpose: KUnit verification of FPGA manager sequencing for both contiguous-buffer and scatter-gather programming flows.
- Important symbols: fill constants (`HEADER_FILL`, `IMAGE_FILL`, `HEADER_SIZE`, `IMAGE_SIZE`); `mgr_stats` records state machine states plus call order; fake ops implement `parse_header`, `write_init`, `write`, `write_sg`, `write_complete`, with `skip_header = true`.
- Dependencies/integration: uses `<linux/fpga/fpga-mgr.h>`, scatterlist helpers, and `fpga_mgr_load()`; allocates `fpga_image_info` and `sg_table` through KUnit-managed cleanup wrappers.
- Risks: success-path only; ops deliberately do not fail on content mismatch, so the tests validate manager sequencing more than manager error handling. The SG test uses one SG entry only, so it does not stress multi-segment iteration or boundary behavior.
- Study notes: the strongest value here is the explicit check that manager state transitions align with each callback, and that `write` vs `write_sg` dispatch depends on `img_info` shape.

## `sources/bpf-next/drivers/fpga/tests/fpga-region-test.c`
- Purpose: KUnit coverage for FPGA region orchestration: finding a region by class and programming through bridge acquisition plus manager invocation.
- Important symbols: `mgr_stats.write_count` and `bridge_stats.cycles_count` reduce behavior to call-count assertions; fake manager implements only `write`; fake bridge increments cycles when transitioning disabled->enabled; `fake_region_get_bridges()` populates `region->bridge_list`.
- Dependencies/integration: couples region core APIs with bridge and manager cores; `fpga_region_register_full()` receives `mgr`, `priv`, and a custom `get_bridges` callback.
- Risks: uses one bridge only, so ordering and rollback across multiple bridges are untested. `fake_region_match()` matches by `dev->parent`, which is sufficient for this test but narrow.
- Study notes: this file shows region responsibility boundaries clearly: region code acquires/manages bridges and invokes the manager, while detailed programming sequence belongs to manager tests.

## `sources/bpf-next/drivers/fpga/ts73xx-fpga.c`
- Purpose: platform FPGA manager driver for TS-73xx boards, programming an onboard Altera Cyclone II through simple MMIO registers.
- Important symbols: config/data register offsets, handshake bits (`TS73XX_FPGA_WRITE_DONE`, `TS73XX_FPGA_LOAD_OK`, `TS73XX_FPGA_CONFIG_LOAD`), and reset timing constants. Ops are `ts73xx_fpga_write_init`, `ts73xx_fpga_write`, `ts73xx_fpga_write_complete`.
- Dependencies/integration: uses `readb/writeb`, `readb_poll_timeout`, `udelay/usleep_range`, and registers with `devm_fpga_mgr_register()` from a `platform_driver`.
- Risks: byte-at-a-time programming is simple but potentially slow; there is no parsing or bitstream validation. `write_complete()` treats missing `LOAD_OK` as `-ETIMEDOUT`, which collapses several hardware-failure modes into one error.
- Study notes: the driver is a straightforward example of FPGA manager callbacks mapping onto bare-metal register protocol: reset, paced byte streaming, then load pulse and completion check.

## `sources/bpf-next/drivers/fpga/versal-fpga.c`
- Purpose: Versal FPGA manager that hands a PDI image to platform firmware using a DMA-coherent buffer.
- Important symbols: `versal_fpga_ops_write()` allocates coherent memory, copies `buf`, calls `zynqmp_pm_load_pdi(PDI_SRC_DDR, dma_addr)`, then frees the buffer; `write_init` is a no-op.
- Dependencies/integration: depends on DMA API and Xilinx/ZynqMP firmware interface (`<linux/firmware/xlnx-zynqmp.h>`); probe enforces a 44-bit DMA mask before `devm_fpga_mgr_register()`.
- Risks: only buffer-based programming is supported here; no SG path, no explicit size validation, and all work is copied into a temporary DMA buffer. Failure visibility is limited to firmware return codes.
- Study notes: architecturally this is thin glue around secure firmware. Most policy and hardware interaction live below the Linux driver boundary.

## `sources/bpf-next/drivers/fpga/xilinx-core.c`
- Purpose: shared implementation for Xilinx Spartan-6/7-series style slave-serial managers, factoring GPIO protocol/state handling away from transport-specific drivers.
- Important symbols: GPIO helpers `get_done_gpio()`, `wait_for_init_b()`, and manager ops `xilinx_core_state`, `xilinx_core_write_init`, `xilinx_core_write`, `xilinx_core_write_complete`; `xilinx_core_devm_gpiod_get()` supports legacy GPIO property names for `"xlnx,fpga-slave-serial"`.
- Dependencies/integration: requires a transport-specific `struct xilinx_fpga_core` with `dev` and `write()` callback; integrates with gpiod and `devm_fpga_mgr_register()`.
- Risks: partial reconfiguration is explicitly rejected. Completion relies on repeated extra clocking by `core->write()` with `0xff`, so transport drivers must preserve that behavior accurately. Timeout/error reporting depends on optional `init_b`.
- Study notes: this file encodes the protocol contract for derived drivers: assert/deassert `prog_b`, wait on `init_b`, stream data through transport callback, then clock until `DONE`.

## `sources/bpf-next/drivers/fpga/xilinx-core.h`
- Purpose: small interface header between transport drivers and the shared Xilinx core logic.
- Important symbols: `struct xilinx_fpga_core` exposes public `dev` and `write()` callback, while shared code fills `prog_b`, `init_b`, `done`; `xilinx_core_probe()` is the single exported entry point.
- Dependencies/integration: transport drivers embed this struct and hand it to `xilinx_core_probe()`.
- Risks: the `write()` callback is the critical contract but minimally documented; transport code must know it may be called both for payload transfer and extra completion padding clocks.
- Study notes: the public/private field split in comments is useful because shared code mutates the GPIO members after probe.

## `sources/bpf-next/drivers/fpga/xilinx-pr-decoupler.c`
- Purpose: FPGA bridge driver for Xilinx PR Decoupler / DFX AXI Shutdown Manager IP, exposing decouple/couple control as bridge enable state.
- Important symbols: MMIO control register at `CTRL_OFFSET`; `CTRL_CMD_DECOUPLE` vs `CTRL_CMD_COUPLE`; `xlnx_pr_decoupler_enable_set()` and `enable_show()` wrap MMIO with clock enable/disable; `xlnx_config_data` selects human-readable bridge name from DT match data.
- Dependencies/integration: platform driver with OF match table, `devm_clk_get("aclk")`, `devm_platform_ioremap_resource()`, and `fpga_bridge_register()/unregister()`.
- Risks: per-call `clk_enable()/clk_disable()` assumes clock can be toggled cheaply and safely around single register accesses. Probe prepares the clock once and only unprepares it on remove or registration failure.
- Study notes: bridge “enable” means fabric coupled, not disabled; `enable_show()` returns `!status`, so register `0` maps to enabled.

## `sources/bpf-next/drivers/fpga/xilinx-selectmap.c`
- Purpose: SelectMAP transport driver layered on `xilinx-core`, writing configuration bytes directly to an MMIO aperture.
- Important symbols: `struct xilinx_selectmap_conf` embeds `xilinx_fpga_core` plus `base`; `xilinx_selectmap_write()` emits each byte with `writeb`; probe optionally acquires `csi` and `rdwr` GPIOs, both active low but driven high here.
- Dependencies/integration: platform driver, OF-compatible list for specific 7-series families, and `xilinx_core_probe()` for shared sequencing.
- Risks: no batching or width optimization; one-byte MMIO writes may be slow. Optional `csi`/`rdwr` GPIOs are acquired but not referenced later, implying they are configured once and left static.
- Study notes: this is the cleanest example of how little a transport driver needs when the common sequencing sits in `xilinx-core.c`.

## `sources/bpf-next/drivers/fpga/xilinx-spi.c`
- Purpose: SPI transport driver for Xilinx slave-serial programming, again layered on `xilinx-core`.
- Important symbols: `xilinx_spi_write()` chunks writes into `SZ_4K` `spi_write()` calls; probe allocates a `xilinx_fpga_core`, sets `core->dev` and `core->write`, then calls `xilinx_core_probe()`.
- Dependencies/integration: SPI device/OF matching, SPI core, and shared Xilinx core logic.
- Risks: fixed 4 KiB chunking is pragmatic but not negotiated with controller limits. Errors during transfer are logged and returned directly; there is no retry or transport-specific recovery.
- Study notes: because `xilinx-core` may call `write()` with padding bytes during completion, the SPI path must behave identically for normal payload and completion clocks.

## `sources/bpf-next/drivers/fpga/zynq-fpga.c`
- Purpose: full-featured Zynq FPGA manager using the PCAP DMA path, SLCR regmap controls, interrupt-driven SG DMA, and bitstream validation.
- Important symbols: extensive register/bit definitions; `zynq_fpga_priv` keeps IRQ, clock, MMIO/regmap, DMA queue state, and completion. Core ops are `write_init`, `write_sg`, `write_complete`, and `state`; `initial_header_size = 128`.
- Dependencies/integration: platform MMIO/IRQ, DMA mapping of `sg_table`, regmap via `syscon`, completion/spinlock synchronization, and FPGA manager core.
- Risks: alignment rules are strict (`sg->offset % 8`, `sg->length % 4`); failures rely on hardware halting DMA cleanly because there is no explicit cancel path. `zynq_fpga_has_sync()` only checks for a swapped sync word pattern, so input format assumptions are narrow.
- Study notes: this is the most stateful manager in the set. The write path hands off from initial queue fill to ISR-driven continuation, then completion logic separately restores shifters/resets and releases partial-reconfig control.

## `sources/bpf-next/drivers/fpga/zynqmp-fpga.c`
- Purpose: ZynqMP FPGA manager using firmware calls for load and status, with an added sysfs `status` attribute.
- Important symbols: `zynqmp_fpga_priv.flags` caches `fpga_image_info.flags`; `write()` allocates coherent memory, copies bitstream, issues `zynqmp_pm_fpga_load()`, and frees; `state()` maps firmware status bit `IXR_FPGA_DONE_MASK` to `FPGA_MGR_STATE_OPERATING`.
- Dependencies/integration: DMA API, ZynqMP firmware API, OF platform driver, and FPGA manager registration with `dev_groups = zynqmp_fpga_groups`.
- Risks: same copy-to-DMA-buffer pattern as Versal; no SG path and limited local validation. `status_show()` returns firmware config status raw as hex, so interpretation is delegated to userspace.
- Study notes: compared with `versal-fpga.c`, this variant preserves incoming manager flags for partial reconfiguration and exposes more status to sysfs.

## `sources/bpf-next/drivers/fsi/Kconfig`
- Purpose: configuration surface for the FSI subsystem, its masters, and client drivers.
- Important symbols/configuration: top-level `FSI` depends on `OF` and selects `CRC4`; optional drivers include GPIO, hub, AST ColdFire, AST2600 Aspeed, I2CR masters, plus `FSI_SCOM`, `FSI_SBEFIFO`, `FSI_OCC`, and `I2CR_SCOM`. `FSI_NEW_DEV_NODE` changes `/dev` layout and legacy numbering behavior.
- Dependencies/integration: build-time enablement gates the corresponding objects in `drivers/fsi/Makefile`.
- Risks: `FSI_NEW_DEV_NODE` is user-visible ABI-affecting behavior; help text explicitly warns about userspace compatibility and numbering offsets.
- Study notes: reading this first helps frame which runtime branches in `fsi-core.c` are compatibility or subsystem-plumbing concerns versus hardware-driver logic.

## `sources/bpf-next/drivers/fsi/Makefile`
- Purpose: object-to-Kconfig mapping for FSI core, masters, and clients.
- Important symbols/configuration: `fsi-core.o` is under `CONFIG_FSI`; each optional driver object follows its matching Kconfig symbol.
- Dependencies/integration: build inclusion is entirely symbol-driven; this file is the authoritative compilation inventory for the subset.
- Risks: none in logic, but it defines subsystem composition and therefore what probe paths can exist in a given kernel.
- Study notes: useful for quickly understanding that `fsi-core.o` is the required substrate and everything else layers on it.

## `sources/bpf-next/drivers/fsi/cf-fsi-fw.h`
- Purpose: ABI-style layout header for the ColdFire coprocessor firmware image and its shared SRAM command/status area.
- Important symbols: firmware header offsets (`HDR_*`), firmware/API version fields, GPIO config slots, command/status register encoding (`CMD_STAT_REG`, `CMD_*`, `STAT_*`), command/response data offsets, arbitration register, and optional trace-buffer opcodes.
- Dependencies/integration: consumed by `fsi-master-ast-cf.c` to patch firmware config, drive copro commands, parse responses, and arbitrate GPIO ownership.
- Risks: this is effectively a firmware/kernel shared ABI; offset or semantic drift would break the driver badly. Big-endian layout matters throughout.
- Study notes: understanding this file is key to following `fsi-master-ast-cf.c`; many “magic” SRAM accesses there are named here.

## `sources/bpf-next/drivers/fsi/fsi-core.c`
- Purpose: central FSI subsystem implementation: bus type, master/slave/device discovery, access APIs, error recovery, sysfs/char-device exposure, and minor allocation.
- Important symbols: `fsi_bus_type`; exported client APIs `fsi_device_read/write/peek`, `fsi_slave_read/write`, `fsi_master_register/unregister/rescan`, `fsi_driver_register/unregister`; scan path `fsi_master_scan()` -> `fsi_slave_init()` -> `fsi_slave_scan()`. Char-device policy is intertwined with `fsi_get_new_minor()` and `CONFIG_FSI_NEW_DEV_NODE`.
- Dependencies/integration: depends on master callbacks declared in `fsi-master.h`, slave/device type definitions from other headers, OF aliasing, CRC4 validation of CFAM/config entries, and tracepoints in `trace/events/fsi.h`.
- Risks: substantial ABI and topology logic lives here. Error handling retries bus operations, can issue TERM or BREAK, and mutates link timing; failures can therefore have side effects. `fsi_slave_claim_range()` is a stub with no overlap enforcement, so multiple claimants are not actually protected.
- Study notes: this file is the subsystem heart. Two especially important themes are 23-bit addressing via slave-ID extension in `fsi_slave_calc_addr()` and the legacy/new `/dev` numbering behavior.

## `sources/bpf-next/drivers/fsi/fsi-master-aspeed.c`
- Purpose: AST2600 hardware FSI master using an OPB bridge to a native FSI engine.
- Important symbols: `fsi_master_aspeed` wraps a generic `fsi_master` plus MMIO base/clock/GPIO; low-level OPB helpers `__opb_read/__opb_write`; exported master callbacks map FSI addresses onto `fsi_base + link * FSI_HUB_LINK_SIZE + id << 21`; `aspeed_master_init()` programs engine reset/mode/delay registers.
- Dependencies/integration: platform driver, clock, optional CFAM reset GPIO and board-specific mux fixup, FSI core registration, and tracepoints for OPB transactions/errors.
- Risks: single `mutex` serializes all HW access; timeouts and `STATUS_ERR_ACK` trigger master reset-style recovery but not deeper per-command retry logic. The probe adds an extra `get_device()` reference after `fsi_master_register()`, yet remove does not obviously `put_device()`, so lifetime management warrants close reading.
- Study notes: compared with GPIO/ColdFire masters, this is a true hardware bridge driver. `tacoma_cabled_fsi_fixup()` is a good example of board-specific policy embedded in the transport.

## `sources/bpf-next/drivers/fsi/fsi-master-ast-cf.c`
- Purpose: FSI master implemented by an Aspeed ColdFire coprocessor running downloaded firmware and arbitrating GPIO ownership with the host.
- Important symbols: `fsi_master_acf` stores GPIO metadata, reserved firmware memory, SRAM pool, optional CVIC, timing, and cached last address. Command construction mirrors protocol encodings (`build_ar_command`, `build_dpoll_command`, `build_epoll_command`, `build_term_command`); copro interaction centers on SRAM `CMD_STAT_REG` plus firmware layout from `cf-fsi-fw.h`.
- Dependencies/integration: reserved memory for firmware image, SCU regmap for ColdFire maps/reset, SRAM gen_pool, Aspeed GPIO copro hooks, optional CVIC SW interrupt, firmware loading via `request_firmware("cf-fsi-fw.bin")`, and FSI core master registration.
- Risks: this is the most complex FSI master here. It spans firmware ABI, GPIO ownership arbitration, external-mode switching, SRAM doorbell protocol, and response retry logic. Any mismatch in SRAM layout, reserved-memory alignment, or GPIO copro ownership can break the bus.
- Study notes: conceptually it parallels `fsi-master-gpio.c` at the protocol level, but offloads bit-banging to firmware. The `last_addr`/relative-address optimization and D_POLL/E_POLL retry flows are worth comparing directly with the GPIO master.

## `sources/bpf-next/drivers/fsi/fsi-master-gpio.c`
- Purpose: software bit-banged FSI master over GPIO pins, implementing the wire protocol directly in Linux.
- Important symbols: `fsi_master_gpio` state includes GPIOs, external-mode flag, delay controls, cached last address, and send/echo timings. Core protocol helpers are `serial_out`, `serial_in`, `build_ar_command`, `read_one_response`, `poll_for_response`, and `fsi_master_gpio_break`.
- Dependencies/integration: GPIO consumer API, FSI protocol constants from `fsi-master.h`, tracepoints, and FSI core master registration.
- Risks: timing-sensitive protocol is executed with local IRQs disabled around critical regions; platform jitter or incorrect GPIO polarity/latency can break communication. Optional `no-gpio-delays` materially changes timing assumptions for performance.
- Study notes: this is the easiest file for learning raw FSI protocol behavior because command/response framing is explicit and not hidden behind hardware or firmware.

## `sources/bpf-next/drivers/fsi/fsi-master-hub.c`
- Purpose: FSI master driver for downstream hub engines discovered as FSI devices, extending topology by exposing more links behind an upstream FSI slave.
- Important symbols: `fsi_master_hub` stores `upstream`, `addr`, and `size`; read/write callbacks forward through `fsi_slave_read/write` into the hub engine’s address window; `hub_master_init()` programs master registers on the upstream device.
- Dependencies/integration: plugs into the FSI bus as an `fsi_driver` matching `engine_type = 0x1c`; claims a slave address range with `fsi_slave_claim_range()`, then registers a nested `fsi_master`.
- Risks: range claiming is only nominal because the core’s claim API does not enforce overlaps. Probe initializes the hub before checking `hub_master_init()`’s return value, so failure handling is thin.
- Study notes: this file demonstrates how FSI topology can recurse: a discovered engine becomes another master that the core then scans like a primary transport.

## `sources/bpf-next/drivers/fsi/fsi-master-i2cr.c`
- Purpose: virtual FSI master over IBM I2C Responder hardware, translating FSI/CFAM access into I2C commands with parity handling.
- Important symbols: parity helpers `i2cr_check_parity32/64`, command builder `i2cr_get_command()`, raw transfer/check-status helpers, and FSI-master callbacks `i2cr_read/i2cr_write`. The static `i2cr_cfam[]` blob emulates minimal CFAM/config space for FSI-core discovery.
- Dependencies/integration: I2C core, `fsi_master_i2cr` wrapper, tracepoints, and FSI core registration. The read/write callbacks reject nonzero `link`/`id` and upper address bits, reflecting limited addressability.
- Risks: emulated CFAM space means discovery is partly synthetic; that is intentional but important. Endianness adaptation is manual and narrow, and status/error clearing depends on I2CR-specific sideband commands.
- Study notes: this is a compatibility bridge more than a native bus master. The CFAM emulation block is the key trick that makes generic FSI-core enumeration work.

## `sources/bpf-next/drivers/fsi/fsi-master-i2cr.h`
- Purpose: small shared declaration header for the I2CR virtual master.
- Important symbols: `struct fsi_master_i2cr` wraps generic `fsi_master`, a mutex, and `i2c_client *`; exported helpers `fsi_master_i2cr_read/write`; `is_fsi_master_i2cr()` detects the transport by parent device type.
- Dependencies/integration: consumed by `fsi-master-i2cr.c` and likely higher-level clients wanting to special-case I2CR-backed masters.
- Risks: transport detection via parent `device->type == &i2c_client_type` is simple but assumes that parent relationship remains stable.
- Study notes: the header is intentionally thin; most behavior stays in the `.c` file.

## `sources/bpf-next/drivers/fsi/fsi-master.h`
- Purpose: shared FSI master ABI for core and transport drivers, plus protocol and hardware-register constants reused across implementations.
- Important symbols: master register offsets (`FSI_MMODE`, `FSI_MRESP0`, etc.), protocol timing/retry constants, command/response encodings, `FSI_MASTER_FLAG_SWCLOCK`, and `struct fsi_master` callback table.
- Dependencies/integration: every master implementation and the core include this; hub/Aspeed hardware register programming and GPIO/ColdFire protocol encoders both rely on the constants here.
- Risks: it is a cross-cutting contract header; semantic changes ripple into all masters and the core.
- Study notes: read this before `fsi-core.c` and any master driver. It defines both the logical master interface and the low-level on-wire constants.

## `sources/bpf-next/drivers/fsi/fsi-occ.c`
- Purpose: OCC userspace and in-kernel access layer built on top of SBEFIFO, sending OCC SRAM commands and exposing a miscdevice plus optional hwmon child device.
- Important symbols: `struct occ`, per-open `struct occ_client`, and response parsing via `struct occ_response`. Core flow is `fsi_occ_submit()` -> `occ_putsram()` -> `occ_trigger_attn()` -> poll `occ_getsram()` until matching sequence/cmd -> checksum verify.
- Dependencies/integration: depends on SBEFIFO command helpers (`sbefifo_submit`, `sbefifo_parse_status`), miscdevice API, optional OF child `occ-hwmon`, and exported `fsi_occ_submit()` for kernel users.
- Risks: command/response framing includes internal sequence-number rewriting and checksum management, so callers must use this API rather than trying to speak raw SRAM protocol. Timeout handling is polling-based and response-matching is strict on sequence and command type.
- Study notes: this file is effectively a protocol adapter from OCC SRAM mailboxes to Linux device APIs. The P9 vs P10 split is mostly in SRAM addresses and command framing.

## `sources/bpf-next/drivers/fsi/fsi-sbefifo.c`
- Purpose: driver for the POWER Self Boot Engine FIFO device, providing both exported in-kernel command submission and a userspace char-device interface with timeout/reset controls.
- Important symbols: FIFO register map and status bits; `struct sbefifo` core state with `broken`, `dead`, `async_ffdc`, and timeout tuning; exported APIs `sbefifo_submit()` and `sbefifo_parse_status()`. Internal command flow is cleanup/reset -> send command words -> read response until EOT -> parse status/FFDC.
- Dependencies/integration: FSI core device accessors, OF child creation for downstream platform devices like OCC, char-device plumbing via `fsi_get_new_minor()`, and uapi ioctl commands from `<uapi/linux/fsi.h>`.
- Risks: robust but intricate state machine. Error paths can mark the FIFO broken and attempt resets; async FFDC collection adds another command path before normal requests. Userspace write queues a pending command and actual execution happens on read, which is easy to misuse if the interface contract is forgotten.
- Study notes: this is the command-transport substrate for `fsi-occ.c`. `sbefifo_parse_status()` is the key decoder for SBE responses and FFDC trailers.

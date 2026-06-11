## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-core.c`
- Purpose: main `ddbridge` core for Digital Devices PCIe DVB bridges. It owns port discovery, DMA buffer setup, TS input/output streaming, frontend attach/detach, redirect chains between inputs and outputs, interrupt work handling, flash reads, sysfs attributes, temp/fan control, and character-device lifecycle.
- Important symbols/configuration: module params such as `adapter_alloc`, `ci_bitrate`, `ts_loop`, `xo2_speed`, `alt_dma`, `no_init`, `stv0910_single`, `dma_buf_num`, `dma_buf_size`, `dummy_tuner`; global `ddbs[]` registry; `redirect_lock`; workqueue `ddb_wq`. Central flows include `ddb_ports_init()`, `ddb_buffers_alloc()`, `ddb_ports_attach()`, `ddb_init()`, and `ddb_init_ddbridge()`.
- DMA/TS path: `ddb_set_dma_table*()` programs hardware DMA descriptor tables; `ddb_input_start/stop*()` and `ddb_output_start/stop()` arm TS and DMA registers; `input_work()` and `output_work()` are IRQ-deferred workers that update DMA state, push packets into DVB demux via `dvb_dmx_swfilter_packets()`, and wake blocking readers/writers. CI/loop userspace access is exposed through `ts_read`, `ts_write`, `ts_poll`, `ts_open`, `ts_release`.
- Frontend/board integration: many demod/tuner attach helpers select hardware based on `port->type` and I2C probing. `ddb_port_probe()` classifies ports by probing CXD/XO2/STV/DRXK/etc. devices, and `dvb_input_attach()` wires demux/net/frontend objects plus special cases for MAX/MCI/XO2/CI hardware.
- Control/config surface: sysfs attributes expose versioning, IRQ counters, gap/fmode tuning, serial numbers, LED/fan/temp state, redirect control, and device IDs. There is also a simple char device with unsupported ioctl path (`ddb_ioctl()` always `-ENOTTY`).
- Dependencies: Linux DVB core, PCI/DMA/I2C/workqueue APIs, many frontend/tuner drivers (`stv090x`, `stv0910`, `cxd2841er`, `tda18212`, `mxl5xx`, MCI/SX8, CI support), plus local register/I/O helpers.
- Risks/study notes: many paths assume partially populated `port->input[]` / `port->output`; teardown relies on `attached` stage machine and careful ordering. Redirect logic mixes mutexes with DMA running checks and is easy to misread. `flashio()` has an explicit big-endian FIXME. Buffer sizing is constrained in init, but alloc failure returns generic `-1` in several places, reducing diagnosability.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-dummy-fe.c`
- Purpose: minimal dummy DVB-C frontend used when `dummy_tuner` is requested for certain `ddbridge` cards.
- Important symbols: `struct ddbridge_dummy_fe_state`, exported `ddbridge_dummy_fe_qam_attach()`, and `ddbridge_dummy_fe_qam_ops`.
- Behavior: reports permanent lock in `ddbridge_dummy_fe_read_status()`, zero BER/SNR/strength/uncorrected blocks, and no-op init/sleep/get_frontend. `set_frontend()` only forwards to tuner `set_params` and closes the I2C gate if present.
- Dependencies/integration: used by `demod_attach_dummy()` in `ddbridge-core.c`; depends on DVB frontend core only.
- Risks/study notes: it is intentionally fake hardware behavior, so any caller expecting real signal metrics or tuning state will get misleading “always locked” semantics.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-dummy-fe.h`
- Purpose: public declaration for the dummy frontend attach helper.
- Important symbols: `ddbridge_dummy_fe_qam_attach()`.
- Dependencies/integration: included by `ddbridge-core.c`; pulls both legacy `linux/dvb/frontend.h` and media `dvb_frontend.h`.
- Risks/study notes: header is intentionally tiny; the only ABI here is the attach function returning a heap-backed `struct dvb_frontend *`.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-hw.c`
- Purpose: hardware description table for `ddbridge` devices. It defines register maps, board capability descriptors, and PCI/subsystem-ID matching.
- Important symbols: `octopus_map`; many `struct ddb_info` instances (`ddb_octopus`, `ddb_v7`, `ddb_ct2_8`, `ddb_s2x_48`, `ddb_ci_s2_pro_a`, etc.); `ddb_device_ids[]`; `get_ddb_info()`.
- Configuration role: `ddb_info` entries encode port counts, I2C masks, board control register patterns, temp/fan/LED presence, transport quirks (`TS_QUIRK_SERIAL`, `TS_QUIRK_REVERSED`, `TS_QUIRK_ALT_OSC`), and MCI/MAX-specific topology.
- Dependencies/integration: consumed very early in probe by `ddbridge-main.c` and later throughout `ddbridge-core.c` for port probing, DMA/IRQ layout, temperature monitoring, and attach policy.
- Risks/study notes: this file is effectively the board-support matrix. Incorrect `ddb_info` values would mis-map ports or select wrong frontend paths even if PCI probing succeeds.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-hw.h`
- Purpose: declarations for hardware-ID matching.
- Important symbols: `DDVID` vendor constant, `struct ddb_device_id`, `get_ddb_info()`.
- Integration: shared between `ddbridge-main.c` and `ddbridge-hw.c`.
- Study note: small header, but it anchors the vendor/subdevice matching contract for the whole driver family.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-i2c.c`
- Purpose: bridge-native I2C master implementation for `ddbridge`.
- Important symbols: `ddb_i2c_cmd()` submits hardware commands and waits on `completion`; `ddb_i2c_master_xfer()` handles 1-message write/read and 2-message write-then-read transactions; `ddb_i2c_add()` builds Linux `i2c_adapter` instances; `ddb_i2c_init()` maps all enabled buses from per-link `ddb_info`.
- Dependencies/integration: uses register layout from `ddb_regmap`, interrupt completion via `ddb_irq_set()`, and low-level MMIO helpers from `ddbridge-io.h`. Port probing and tuner attach in `ddbridge-core.c` depend on these adapters.
- Error handling: timeout path dumps global and per-link interrupt state plus I2C monitor registers, then returns `-EIO`.
- Risks/study notes: transfer support is intentionally narrow; unsupported message patterns fall back to `-EIO`. Completion is interrupt-driven, so misconfigured IRQ routing will look like I2C timeout rather than a clearer bus-init failure.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-i2c.h`
- Purpose: I2C init/release declarations plus a set of small helper wrappers around `i2c_transfer()`.
- Important symbols: `ddb_i2c_init()`, `ddb_i2c_release()`, helpers like `i2c_io()`, `i2c_read_regs16()`, `i2c_write_reg16()`.
- Integration: heavily used by `ddbridge-core.c` for board probing, tuner pinging, sensor reads, EEPROM/serial access, and LED/XO2 programming.
- Risks/study notes: helpers normalize success to `0` and failure to `-1`, which is convenient but loses richer kernel error codes.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-io.h`
- Purpose: thin MMIO wrapper layer for device-wide and link-tagged register access.
- Important symbols: `ddbreadl/ddbwritel`, `ddblreadl/ddblwritel`, `ddbcpyto/ddbcpyfrom`, `safe_ddbreadl()`.
- Integration: used across all `ddbridge` source files to centralize register access and tagged link offsets.
- Risks/study notes: `safe_ddbreadl()` converts `~0` reads to `0` after logging, which avoids propagating all-ones sentinel values but can mask the underlying bus fault after the first report.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-main.c`
- Purpose: PCI driver entrypoint for `ddbridge`.
- Important symbols: `msi` module param; `ddb_probe()`; `ddb_remove()`; IRQ/MSI helpers `ddb_irq_init()`, `ddb_irq_disable()`, `ddb_msi_exit()`, `ddb_irq_exit()`; PCI ID table `ddb_id_table`.
- Probe flow: enable PCI, set DMA mask, allocate `struct ddb`, resolve board info via `get_ddb_info()`, map BAR0, read `hwid/regmapid`, zero DMA bases, initialize IRQs, then hand off to `ddb_init()`.
- Integration: this file is the shell around the deeper core in `ddbridge-core.c`; it only knows enough to bring hardware online and tear it down.
- Risks/study notes: cleanup is layered but manual. MSI path can request either 1 or 2 vectors and changes interrupt masks accordingly, so debugging interrupt issues requires checking both `ddb_irq_init()` and the split handlers in core.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-max.c`
- Purpose: support for MAX-series satellite hardware, including MXL5xx and MCI/SX8 cards plus LNB/DiSEqC control.
- Important symbols/configuration: module params `fmode`, `fmode_sat`, `old_quattro`; LNB helpers `lnb_command()`, `lnb_set_tone()`, `lnb_set_voltage()`, `lnb_set_sat()`; frontend hooks `max_set_voltage()`, `max_set_tone()`, `max_send_master_cmd()`; attach paths `ddb_fe_attach_mxl5xx()` and `ddb_fe_attach_mci()`.
- Integration role: after `ddbridge-core.c` chooses a MAX/MCI port type, these helpers attach the frontend and override SEC operations so board-level switching logic controls tuner input/LNB wiring.
- Dependencies: local `ddbridge-mci.h`, `mxl5xx.h`, DVB SEC API, register definitions in `ddbridge-regs.h`.
- Risks/study notes: `fmode` changes physical routing semantics quite a lot, especially for quattro/old-quattro mapping. Shared LNB state is link-global and mutex-protected, so misreads can happen if studying per-frontend behavior without following `link->lnb`.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-max.h`
- Purpose: declarations for MAX-specific helpers.
- Important symbols: `ddb_lnb_init_fmode()`, `ddb_fe_attach_mxl5xx()`, `ddb_fe_attach_mci()`.
- Integration: imported by `ddbridge-core.c`.
- Study note: no local types are defined here; it is a narrow extension point into MAX/MCI support.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-mci.c`
- Purpose: shared microcode-command transport for MCI-based boards such as MAX SX8.
- Important symbols: global `mci_list`; `mci_reset()`; `ddb_mci_config()`; `_mci_cmd_unlocked()`; public `ddb_mci_cmd()`; `ddb_mci_attach()`.
- Behavior: groups multiple logical frontends onto a shared `mci_base` keyed by link or port, installs IRQ completion handler `mci_handler()`, serializes command execution with `mci_lock`, and copies frontend ops from a caller-provided `mci_cfg`.
- Dependencies/integration: used by `ddbridge-max.c` and implemented concretely by `ddbridge-sx8.c`; depends on `ddbridge_irq_set()` and MCI register definitions from `ddbridge-mci.h`.
- Risks/study notes: shared-base lifetime is refcounted manually via `base->count` and a global list, so release correctness depends on matching behavior in consumer drivers.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-mci.h`
- Purpose: public MCI protocol/register definitions and struct layout.
- Important symbols: MCI control/result register offsets and flags, SX8 TS config bits, command IDs (`MCI_CMD_SEARCH_DVBS`, `SX8_CMD_START_IQ`, etc.), result status constants, and the protocol structs `mci_command`, `mci_result`, `mci_base`, `mci`, `mci_cfg`.
- Integration: forms the ABI between generic MCI transport and board-specific implementations like SX8.
- Risks/study notes: union-heavy packed command/result structs rely on exact field layout; this is effectively a firmware command ABI, so changes must stay wire-compatible.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-regs.h`
- Purpose: central register/bitfield definitions for the `ddbridge` MMIO block.
- Important symbols: SPI, GPIO, board control, interrupt, temp monitor, I2C, DMA buffer, CI, and LNB register offsets plus associated bit masks.
- Integration: used throughout core, I2C, MAX, and MCI code; this is the hardware contract layer.
- Study note: the file makes it clear that several unrelated functional blocks share the same BAR and that CI/LNB both sit at `0x400` depending on hardware type.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-sx8.c`
- Purpose: frontend implementation for MAX SX8 MCI DVB-S/S2/S2X hardware.
- Important symbols: `struct sx8_base` tracks shared tuner/demod/LDPC/IQ resource allocation; `struct sx8` holds per-frontend state; core operations `start()`, `start_iq()`, `stop()`, `read_status()`, `set_parameters()`, `set_input()`, `release()`; exported config `ddb_max_sx8_cfg`.
- Resource model: supports up to 4 tuners and 8 demods, with explicit admission control based on aggregate LDPC bitrate (`MAX_LDPC_BITRATE`) and special handling for IQ/direct modes. `tuner_lock` serializes resource allocation across all instances on the shared base.
- Integration: plugs into generic MCI attach from `ddbridge-mci.c` and MAX SEC wrappers from `ddbridge-max.c`.
- Risks/study notes: this file embeds scheduling policy, not just tuning. Locking and accounting in `used_ldpc_bitrate`, `demod_in_use`, and `tuner_use_count` are central to correctness; if they drift, demod admission or cleanup will misbehave.

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge.h`
- Purpose: master internal header for the `ddbridge` driver family.
- Important symbols: version string, global limits, link tagging macros, all major structs (`ddb_regmap`, `ddb_info`, `ddb_dma`, `ddb_dvb`, `ddb_i2c`, `ddb_port`, `ddb_link`, `ddb`), port/tuner type enums, TS quirk flags, and cross-file function prototypes.
- Integration role: this is the type-level map of the whole subsystem; nearly every `ddbridge` source includes it.
- Study note: `struct ddb_io` is typedef-aliased to both `ddb_input` and `ddb_output`, which explains why redirect logic can treat them symmetrically in core code.

## `sources/bpf-next/drivers/media/pci/dm1105/Kconfig`
- Purpose: Kconfig entry for the SDMC DM1105 DVB PCI driver.
- Important configuration: `CONFIG_DVB_DM1105` depends on `DVB_CORE`, `PCI`, `I2C`, `I2C_ALGOBIT`, `HAS_IOPORT`, and `RC_CORE`; auto-selects several frontend/tuner drivers when `MEDIA_SUBDRV_AUTOSELECT` is enabled.
- Integration: controls whether `dm1105.o` is built and ensures the supporting demod/tuner modules are available.
- Study note: the dependency on `I2C_ALGOBIT` matches the driver’s fallback GPIO bit-banged I2C path.

## `sources/bpf-next/drivers/media/pci/dm1105/Makefile`
- Purpose: build rule for the DM1105 driver.
- Important configuration: `obj-$(CONFIG_DVB_DM1105) += dm1105.o`; adds `ccflags-y` include path for `drivers/media/dvb-frontends`.
- Integration: the extra include path is required because `dm1105.c` directly includes frontend headers from that subtree.
- Study note: no split objects; all driver logic is in one translation unit.

## `sources/bpf-next/drivers/media/pci/dm1105/dm1105.c`
- Purpose: full DVB PCI driver for SDMC DM1105-based cards, including board detection, DMA TS capture, I2C, IR, demux, and frontend attachment.
- Important symbols/configuration: board IDs and `dm1105_board` tables, `card[]` and `ir_debug` module params, many chip register/bit definitions, `struct dm1105_dev`, custom I2C engine `dm1105_i2c_xfer()`, GPIO-based I2C helpers for special boards, DMA helpers, IRQ handler `dm1105_irq()`, `frontend_init()`, and PCI probe/remove.
- Integration role: monolithic driver that builds both DVB and RC stacks. It creates two I2C adapters (native and GPIO bit-banged), sets up `dvb_demux`/`dmxdev`/`dvb_net`, attaches one of several supported demod+tuner combinations, and feeds TS data from a coherent DMA ring into `dvb_dmx_swfilter_packets()`.
- Dependencies: numerous frontend drivers (`stv0299`, `stv0288`, `si21xx`, `cx24116`, `ds3000`, `ts2020`, etc.), RC core, DMA API, legacy I/O port accessors.
- Risks/study notes: the file carries a large amount of legacy board-specific behavior. Error handling often returns `-1`/generic failures. Removal does not delete `i2c_bb_adap`, which is notable given probe adds both adapters. DMA buffer validation is heuristic (`0x47` checks) and resets the engine after repeated mismatches.

## `sources/bpf-next/drivers/media/pci/dt3155/Kconfig`
- Purpose: Kconfig entry for the DT3155 frame grabber V4L2 driver.
- Important configuration: `CONFIG_VIDEO_DT3155` depends on `PCI` and `VIDEO_DEV`, and selects `VIDEOBUF2_DMA_CONTIG`.
- Integration: enables building the single `dt3155` module.
- Study note: unlike the DVB drivers here, this is a V4L2 capture device with contiguous DMA buffers.

## `sources/bpf-next/drivers/media/pci/dt3155/Makefile`
- Purpose: build rule for the DT3155 driver.
- Important configuration: `obj-$(CONFIG_VIDEO_DT3155) += dt3155.o`.
- Integration: single-object build, matching the monolithic implementation style in `dt3155.c`.

## `sources/bpf-next/drivers/media/pci/dt3155/dt3155.c`
- Purpose: V4L2 PCI frame-grabber driver for the DT3155 board.
- Important symbols: internal I2C helpers `read_i2c_reg()/write_i2c_reg()`, vb2 ops (`dt3155_queue_setup`, `dt3155_start_streaming`, `dt3155_stop_streaming`, `dt3155_buf_queue`), IRQ handler `dt3155_irq_handler_even()`, V4L2 ioctl ops for format/input/standard control, `dt3155_init_board()`, and PCI probe/remove.
- Streaming model: greyscale capture only (`V4L2_PIX_FMT_GREY`), one plane sized `width * height`, DMA programmed into separate even/odd field addresses/strides. IRQ completion rotates queued buffers and timestamps them.
- Integration: uses vb2 DMA-contig, V4L2 device/video nodes, PCI MMIO, and an internal register-over-I2C control path to configure the capture ASIC/ADC.
- Risks/study notes: driver only exposes fixed formats and limited input switching. Remove path retrieves `struct v4l2_device *` via `pci_get_drvdata()`, but probe never sets PCI drvdata explicitly in visible code, so teardown assumptions deserve scrutiny. Stop-streaming waits 45 ms because DMA stop semantics are unclear.

## `sources/bpf-next/drivers/media/pci/dt3155/dt3155.h`
- Purpose: register definitions, versioning, and private-state struct for DT3155.
- Important symbols: MMIO offsets, internal I2C-register indices, bit masks for capture/IRQ/configuration, `DT3155_ID`, and `struct dt3155_priv`.
- Integration: shared only by `dt3155.c`, but it documents the board programming model clearly.
- Study note: `dt3155_priv` keeps software mirrors of `csr2` and `config`, which explains the incremental register programming in the C file.

## `sources/bpf-next/drivers/media/pci/intel/Kconfig`
- Purpose: top-level Intel media PCI Kconfig plus helper-library entry for `IPU_BRIDGE`.
- Important configuration: sources `ipu3`, `ipu6`, and `ivsc` subtrees; defines `CONFIG_IPU_BRIDGE` with `ACPI` and `I2C` dependencies.
- Integration: `IPU_BRIDGE` is a helper library for Windows-designed ACPI camera topologies and is used by Intel camera drivers rather than being a standalone capture driver.
- Study note: the help text frames it as a bridge layer for systems with incomplete native firmware graph data.

## `sources/bpf-next/drivers/media/pci/intel/Makefile`
- Purpose: Intel media PCI build orchestration.
- Important configuration: builds `ipu-bridge.o` under `CONFIG_IPU_BRIDGE`; always descends into `ipu3/` and `ivsc/`; conditionally into `ipu6/`.
- Integration: `ipu-bridge.o` is compiled as a sibling helper library, not inside `ipu3/`.

## `sources/bpf-next/drivers/media/pci/intel/ipu-bridge.c`
- Purpose: ACPI/software-node bridge that synthesizes camera fwnode graph data for Intel IPU drivers on platforms whose firmware does not describe usable Linux media topology.
- Important symbols/configuration: `ipu_supported_sensors[]` maps ACPI HIDs to allowed link frequencies; DMI quirk table `upside_down_sensor_dmi_ids`; IVSC discovery helpers (`ipu_bridge_get_ivsc_acpi_dev()`, `ipu_bridge_get_ivsc_csi_dev()`, `ipu_bridge_check_ivsc_dev()`); SSDB parsing via `ipu_bridge_parse_ssdb()`; software-node construction helpers; exported entrypoints `ipu_bridge_init()` and `ipu_bridge_instantiate_vcm()`.
- Integration role: discovers supported ACPI sensors, parses SSDB and `_PLD`, creates software-node graph endpoints, optionally inserts IVSC/MEI CSI intermediates, binds those as secondary fwnodes, and can instantiate VCM I2C clients asynchronously from workqueue context.
- Dependencies: ACPI, DMI, software-node/property/fwnode APIs, V4L2 fwnode helpers, MEI/IVSC naming conventions, runtime PM.
- Risks/study notes: this file is policy-heavy. Sensor support is whitelist-based, so unsupported HIDs are intentionally ignored. It also relies on ACPI consumer relationships and software-node lifetime rules; mistakes here show up as graph/probe-order failures rather than simple device-detection errors.

## `sources/bpf-next/drivers/media/pci/intel/ipu3/Kconfig`
- Purpose: Kconfig for the Intel IPU3 CIO2 CSI-2 receiver driver.
- Important configuration: `CONFIG_VIDEO_IPU3_CIO2` depends on `VIDEO_DEV`, `PCI`, `ACPI || COMPILE_TEST`, `X86`, and tolerates `IPU_BRIDGE` being built or absent; selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `V4L2_FWNODE`, and `VIDEOBUF2_DMA_SG`.
- Integration: this is the consumer-facing IPU3 capture block that can use `IPU_BRIDGE` when firmware graph data is missing.

## `sources/bpf-next/drivers/media/pci/intel/ipu3/Makefile`
- Purpose: build rule for the IPU3 CIO2 driver.
- Important configuration: `obj-$(CONFIG_VIDEO_IPU3_CIO2) += ipu3-cio2.o`.
- Integration: single compiled object in this visible subset; the actual implementation file is outside the provided prompt.

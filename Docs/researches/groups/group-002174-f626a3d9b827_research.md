## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-core.c`
- Purpose: main PCI/V4L2/DVB driver core for NXP SAA7164 boards. It owns module parameters, PCI probe/remove, firmware/bootstrap sequencing, IRQ dispatch, deferred work, debugfs, and per-port/device initialization.
- Important symbols/configuration:
  - Module params control diagnostics and buffering: `saa_debug`, `fw_debug`, `encoder_buffers`, `vbi_buffers`, `waitsecs`, `card[]`, `print_histogram`, `crc_checking`, `guard_checking`, `enable_msi`.
  - Global device tracking uses `saa7164_devcount`, `devlist`, `saa7164_devlist`.
  - Per-buffer validators: `saa7164_pack_verifier()` for MPEG-PS pack headers, `saa7164_ts_verifier()` for TS sync and continuity-counter checks on fixed PIDs `0xf1/0xf2`.
  - Histogram helpers record IRQ/service/read/poll timing and can dump once via `print_histogram`.
  - Deferred handlers: `saa7164_work_enchandler()`, `saa7164_work_vbihandler()`, `saa7164_work_cmdhandler()`.
  - IRQ fanout: `saa7164_irq()` maps hardware interrupt IDs to TS, encoder, VBI, or command handling.
  - PCI lifecycle: `saa7164_initdev()` and `saa7164_finidev()`.
- Dependencies:
  - Uses Linux PCI, IRQ, workqueue, debugfs, kthread, V4L2, DVB APIs.
  - Calls many local subsystems declared in `saa7164.h`: firmware download, bus setup, API messaging, I2C registration, card setup, DVB/encoder/VBI registration, buffer config.
- Integration role:
  - This is the orchestration layer tying the bus/firmware/API layers to Linux-facing media nodes.
  - TS ports are handled directly in interrupt context via `dvb_dmx_swfilter_packets`; encoder/VBI use deferred work and copy DMA buffers into software read queues for `read()` users.
- Risks:
  - `saa7164_work_enchandler()` and `saa7164_work_vbihandler()` advance `rp` with `% 8`, while bounds check uses `port->hwcfg.buffercount`; if buffer count differs from 8 this looks fragile.
  - `memcpy(ubuf->data, buf->cpu, ubuf->actual_size)` copies the destination size, not `buf->actual_size`; correctness depends on exact size matching.
  - `saa7164_dev_setup()` increments `refcount` but only `saa7164_dev_unregister()` decrements it; ownership is non-obvious and worth tracing with error paths.
  - Debugfs seq iteration unlocks the global list lock before returning entries; list mutation between `start/next/show` could race.
  - Many probe-time failures after `fail_fw:` return success, meaning partial device registration is intentionally tolerated.
- Study notes:
  - Trace `port->hwcfg`, `bufcounter`, and `interruptid` population from `saa7164_api_enum_subdevs()`.
  - Pair this file with `saa7164-buffer.c`, `saa7164-api.c`, and `saa7164-bus.c` to understand DMA ownership and firmware command flow.

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-dvb.c`
- Purpose: DVB transport-side support for SAA7164 boards, including frontend attachment, demux/net registration, and TS DMA stream state transitions.
- Important symbols/configuration:
  - Board-specific demod/tuner configs for `tda10048`, `tda18271`, `s5h1411`, `lgdt3306a`, `si2168`, `si2157`.
  - `si2157_attach()` dynamically instantiates an I2C client and pins the tuner module with `try_module_get()`.
  - Port state helpers mirror firmware DMA states: `saa7164_dvb_stop_port()`, `..._acquire_port()`, `..._pause_port()`, `..._start_port()`.
  - Feed reference counting is via `dvb->feeding` in `saa7164_dvb_start_feed()` / `saa7164_dvb_stop_feed()`.
  - `dvb_register()` allocates DMA buffers, registers adapter/frontend/demux/dmxdev/frontends/net.
- Dependencies:
  - DVB core, demux, dmxdev, frontend attach helpers, I2C device creation.
  - Firmware API transition/control functions and buffer allocator from the SAA7164 core.
- Integration role:
  - Bridges firmware-managed TS DMA into the Linux DVB stack; actual packet delivery comes from `saa7164_core.c` calling `dvb_dmx_swfilter_packets()` on TS IRQs.
  - Board switch in `saa7164_dvb_register()` is the hardware topology map from board ID to concrete frontend+tuner chain.
- Risks:
  - `saa7164_dvb_acquire_port()` treats `SAA_ERR_ALREADY_STOPPED` as acceptable for acquire, which may reflect odd firmware semantics or a lax check.
  - DMA buffers allocated before `dvb_register_adapter()` are not explicitly freed on registration failure here; cleanup relies on later unregister or probe unwind outside this function.
  - Several I2C attach paths do not propagate detailed error causes; failures collapse to `-1`/`-ENODEV`.
- Study notes:
  - Compare each board case against `saa7164_board` definitions to verify bus selection and port numbering.
  - Trace `saa7164_buffer_cfg_port()` to see how DVB DMA buffers are exposed to firmware.

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-encoder.c`
- Purpose: V4L2 MPEG encoder interface for analog capture ports, including controls, tuner/input routing, streaming lifecycle, and `read()`-based delivery.
- Important symbols/configuration:
  - Bitrate limits: `ENCODER_MIN_BITRATE`, `ENCODER_MAX_BITRATE`, `ENCODER_DEF_BITRATE`.
  - `SAA7164_SIZEIMAGE` is a dummy non-zero V4L2 `sizeimage` because the driver only supports `read()`, not streaming I/O.
  - `saa7164_encoder_configure()` syncs cached port state into `encoder_params` and configures DIF/audio through firmware APIs.
  - Dynamic buffer allocation in `saa7164_encoder_buffers_alloc()` depends on `stream_type`: TS uses 188x312, PS uses 128x256.
  - File ops use per-open `struct saa7164_encoder_fh`; first active reader triggers hardware start.
  - V4L2 controls populate `encoder_params` and some immediately push hardware changes.
- Dependencies:
  - V4L2 core, controls, tuner API, DVB frontend tuner ops for analog frequency tuning, and local API/buffer helpers.
- Integration role:
  - Creates `/dev/video*` MPEG nodes for encoder ports; data path is DMA buffer -> deferred work clone into software queue -> user `read()`/`poll()`.
  - Shares analog tuner state with the corresponding TS port in `saa7164_s_frequency()`.
- Risks:
  - `saa7164_encoder_buffers_alloc()` ignores failure of user-buffer allocations after hard buffers are allocated; queue depth may silently shrink.
  - `fops_poll()` checks `list_buf_used` without `dmaqueue_lock`.
  - `read()`/`poll()` start streaming with a fixed `msleep(200)` warmup, which is simple but latency-prone.
  - `stream_type` control changes cached parameters, but there is no visible guard against changing format mid-stream.
- Study notes:
  - Trace `saa7164_api_set_encoder()` / `get_encoder()` to map V4L2 controls to firmware command payloads.
  - Compare with `saa7164-vbi.c`; both reuse the same soft-buffer queue pattern.

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-fw.c`
- Purpose: low-level firmware downloader and boot-status manager for SAA7164 rev2/rev3 devices.
- Important symbols/configuration:
  - Firmware filenames/sizes: `v4l-saa7164-1.0.2-3.fw` and `NXP7164-2010-03-10.1.fw`.
  - `struct fw_header` describes image segments and versioning from the firmware blob.
  - Poll helpers `saa7164_dl_wait_ack()` / `saa7164_dl_wait_clr()` synchronize with bootloader handshake registers.
  - `saa7164_downloadimage()` copies image chunks into MMIO download windows and drives the ready/ack protocol.
  - `saa7164_downloadfirmware()` handles three cases: already booted, ROM bootloaders still booting, or full disk upload including optional second-stage bootloader.
- Dependencies:
  - Linux firmware loader, MMIO access macros from `saa7164.h`, register constants from `saa7164-reg.h`.
- Integration role:
  - Required early in probe before descriptor parsing, bus setup, I2C registration, or media-node registration can succeed.
- Risks:
  - `srcbuf` always allocates 4 MiB regardless of actual image size.
  - Timeouts are open-coded with mixed units (`timeout -= 10` while sleeping 100 ms or 10 ms), so names are more symbolic than exact.
  - Heavy use of raw header arithmetic and mixed bootloader/firmware offsets is easy to misread; comments even note a possible bounds issue for older firmware.
  - Logging uses `KERN_ERR` for normal progress in some paths (`starting firmware download(...)`), which can pollute error logs.
- Study notes:
  - Read this alongside `saa7164-reg.h` to understand the download mailbox protocol and boot-status bits.
  - The device apparently supports ROM + staged firmware boot; the code preserves that model instead of assuming a single monolithic image.

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-i2c.c`
- Purpose: exposes SAA7164 firmware-mediated I2C buses as Linux `i2c_adapter`s.
- Important symbols/configuration:
  - `i2c_xfer()` translates Linux I2C messages into `saa7164_api_i2c_read()` / `..._write()`.
  - Supports combined write-then-read when two adjacent messages target the same address.
  - Adapter template advertises only `I2C_FUNC_I2C`.
  - `saa7164_i2c_register()` populates adapter/client templates and calls `i2c_add_adapter()`.
- Dependencies:
  - Linux I2C core plus SAA7164 API functions.
- Integration role:
  - Lets stock demod/tuner drivers run unchanged on top of a firmware RPC layer instead of direct hardware I2C.
- Risks:
  - `saa7164_i2c_register()` ignores the return value of `i2c_add_adapter()` and instead reports `bus->i2c_rc`, which is never set here.
  - No special handling for more complex I2C transaction patterns beyond simple write, read, and write+read.
- Study notes:
  - Trace `saa7164_api_i2c_read/write()` and the `unitid` helpers in `saa7164-cards.c` to see how adapter+address maps onto firmware endpoints.

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-reg.h`
- Purpose: shared numeric contract for SAA7164 firmware/bus/register protocol.
- Important symbols/configuration:
  - Driver/firmware result codes like `SAA_OK`, `SAA_ERR_ALREADY_STOPPED`, `SAA_ERR_TIMEOUT`.
  - Bootloader status bits: `SAA_DEVICE_IMAGE_SEARCHING`, `..._LOADING`, `..._BOOTING`, corruption/no-image flags.
  - Download/status register offsets such as `SAA_DEVICE_VERSION`, `SAA_DOWNLOAD_FLAGS`, `SAA_SECONDSTAGEERROR_FLAGS`.
  - Descriptor subtype IDs and firmware control selectors (`GET_FW_VERSION_CONTROL`, `EXU_GPIO_CONTROL`, DMA state constants, encoder/audio control selectors).
- Dependencies:
  - Used throughout core/fw/api/bus code.
- Integration role:
  - This header is the ABI map between the Linux driver and SAA7164 firmware/hardware-visible descriptors.
- Risks:
  - Several namespaces overlap or duplicate (`SET_DEBUG_LEVEL_CONTROL` appears twice; `SAA_DOWNLOAD_FLAGS` and `SAA_DOWNLOAD_FLAG` alias).
  - Comments note error-code cleanup is unfinished.
- Study notes:
  - Use this as the index when decoding `saa7164-api.c` command payloads and the firmware download state machine.

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-types.h`
- Purpose: packed structure definitions for descriptors, command envelopes, DMA metadata, encoder/VBI control payloads, and firmware info exchanged with hardware/firmware.
- Important symbols/configuration:
  - Hardware-facing descriptors: `tmComResHWDescr`, `tmComResInterfaceDescr`, `tmComResBusDescr`, `tmComResDMATermDescrHeader`, format descriptors for TS/PS/VBI.
  - Command path types: `tmComResInfo`, `enum tmComResCmd`, `struct cmd`.
  - DMA/buffer structs: `tmBuffer`, `tmHWStreamParameters`, `tmStreamParameters`.
  - Encoder control payloads: bitrate, aspect ratio, GOP, audio defaults, tuner standards.
- Dependencies:
  - Included by `saa7164.h`; consumed by probe, API, bus, and stream setup code.
- Integration role:
  - Encodes the driver/firmware binary interface; several structures are copied directly from MMIO or sent over the command ring.
- Risks:
  - `tmComResInterfaceDescr` is intentionally not `packed`; comment admits manual padding was used because layout matching was uncertain.
  - Any compiler/layout drift would break descriptor parsing silently.
- Study notes:
  - Map each struct to where it is filled or consumed: descriptor structs in `saa7164-core.c`, stream parameter structs in DVB/encoder/VBI registration, control payloads in API code.

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-vbi.c`
- Purpose: V4L2 VBI capture interface layered on top of SAA7164 VBI DMA ports.
- Important symbols/configuration:
  - `saa7164_vbi_configure()` derives VBI timing/size from the associated encoder port.
  - Buffer allocation is fixed to NTSC-like parameters: `samplesperline=1440`, `numberoflines=18`, `pitch=1440`.
  - VBI format ioctl path reports raw greyscale VBI with explicit start/count fields.
  - Streaming lifecycle mirrors encoder logic: allocate DMA and user buffers, configure port, call `saa7164_api_set_vbi_format()`, transition STOP/ACQUIRE/PAUSE/RUN.
- Dependencies:
  - Reuses encoder helper APIs for standard/input/frequency; depends on local buffer helpers and firmware transition routines.
- Integration role:
  - Creates `/dev/vbi*` nodes and shares tuner/mux state with its paired encoder port via `enc_port`.
- Risks:
  - Code is explicitly NTSC-specific in visible buffer sizing/format reporting.
  - `fops_poll()` blocks in `wait_event_interruptible()` for non-`O_NONBLOCK` callers, which is unusual for poll semantics.
  - Like encoder code, used-list checks are sometimes done without holding `dmaqueue_lock`.
- Study notes:
  - Compare `port->enc_port = &dev->ports[port->nr - 2]` with the port numbering constants in `saa7164.h`; that pairing is essential to the analog/VBI model.

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164.h`
- Purpose: central driver interface/header for SAA7164, defining board IDs, port model, runtime structs, exported entry points, and MMIO/debug macros.
- Important symbols/configuration:
  - Board catalog and port constants: TS1/TS2/ENC1/ENC2/VBI1/VBI2.
  - Debug bitmask levels from `DBGLVL_FW` through `DBGLVL_CPU`.
  - Core runtime structs: `saa7164_dev`, `saa7164_port`, `saa7164_buffer`, `saa7164_dvb`, `saa7164_i2c`, encoder/VBI parameter structs.
  - `dprintk()` expects a local `dev` variable in scope, shaping coding style across the driver.
  - MMIO helpers: `saa7164_readl/writel` use `dev->lmmio`; `saa7164_readb/writeb` actually call `readl/writel` on `bmmio`.
- Dependencies:
  - Pulls in Linux PCI/I2C/threading/media headers and the register/type headers.
- Integration role:
  - Shared contract binding all SAA7164 compilation units together.
- Risks:
  - Macro-based MMIO access depends on local variable naming and hides address arithmetic.
  - `saa7164_readb/writeb` names do not match the underlying `readl/writel` use.
- Study notes:
  - Start here before reading other SAA7164 files; it explains the intended stack and the state held per device and per port.

## `sources/bpf-next/drivers/media/pci/smipcie/Kconfig`
- Purpose: kernel build option for the SMI PCIe DVB driver.
- Important symbols/configuration:
  - `config DVB_SMIPCIE` is a tristate gated on `DVB_CORE`, `PCI`, `I2C`, and `RC_CORE`.
  - Auto-selects demod/tuner dependencies when `MEDIA_SUBDRV_AUTOSELECT` is enabled: `DVB_M88DS3103`, `DVB_SI2168`, `DVB_TS2020`, `MEDIA_TUNER_M88RS6000T`, `MEDIA_TUNER_SI2157`.
  - Selects `I2C_ALGOBIT`, matching the software bit-banged I2C implementation in the driver.
- Integration role:
  - Declares supported boards: DVBSky S950 V3, S952 V3, T9580 V3.
- Study notes:
  - This file shows the driver depends on RC support and external frontend drivers, which matches the source layout.

## `sources/bpf-next/drivers/media/pci/smipcie/Makefile`
- Purpose: build recipe for the SMI PCIe driver.
- Important symbols/configuration:
  - Aggregates `smipcie-main.o` and `smipcie-ir.o` into `smipcie.o`.
  - Tied to `CONFIG_DVB_SMIPCIE`.
  - Adds include paths for tuner and frontend headers under `drivers/media`.
- Integration role:
  - Confirms the functional split: core device/DVB logic in `main`, IR logic in `ir`.
- Study notes:
  - The explicit `ccflags-y` explains why frontend-specific headers are directly included from driver code.

## `sources/bpf-next/drivers/media/pci/smipcie/smipcie-ir.c`
- Purpose: infrared receiver support for SMI PCIe boards using rc-core raw IR events.
- Important symbols/configuration:
  - Sampling constants: `SMI_SAMPLE_PERIOD=83` and derived idle threshold `SMI_SAMPLE_IDLEMIN`.
  - IRQ control helpers: `smi_ir_enableInterrupt()`, `...disable...`, `...clear...`, `smi_ir_stop()`.
  - `smi_raw_process()` decodes packed duration samples into `ir_raw_event`s.
  - `smi_ir_decode()` reads device IR FIFO/registers, pushes raw events, and synthesizes a trailing idle event on `rbIRhighidle`.
  - `smi_ir_init()` allocates/registers `rc_dev`; `smi_ir_exit()` unregisters and tears down.
- Dependencies:
  - `rc-core`, device register macros from `smipcie.h`, and main driver IRQ path.
- Integration role:
  - Called from `smi_irq_handler()` in `smipcie-main.c`; provides remote-control input alongside DVB transport.
- Risks:
  - `smi_ir_exit()` calls both `rc_unregister_device()` and `rc_free_device()`. In rc-core, unregister often frees the device; double-free risk depends on API expectations.
  - `smi_ir_decode()` assumes `ir_count` fits in `ir->irData[256]`; visible code does not bound-check.
- Study notes:
  - Check rc-core lifetime rules if auditing for bugs; this file is otherwise self-contained.

## `sources/bpf-next/drivers/media/pci/smipcie/smipcie-main.c`
- Purpose: main SMI PCIe DVB driver for DVBSky/TechnoTrend boards, covering hardware init, software I2C, DMA setup, DVB demux/frontend hookup, IRQ dispatch, and PCI probe/remove.
- Important symbols/configuration:
  - `smi_hw_init()` programs muxing, DTV registers, clears interrupts, resets demods.
  - Software I2C is implemented with per-line GPIO-style control over `I2C_A_SW_CTL` and `I2C_B_SW_CTL`, registered via `i2c_bit_add_bus()`.
  - Transport DMA path:
    - `smi_port_init()` allocates up to two coherent DMA buffers per TS port and sets register offsets per port.
    - `smi_dma_xfer()` runs in `system_bh_wq`, inspects completion state, feeds TS packets to `dvb_dmx_swfilter_packets()`, and restarts DMA.
    - `smi_start_feed()` / `smi_stop_feed()` reference-count demux users and control DMA/interrupt enablement.
  - Frontend attach logic supports `m88ds3103+ts2020`, `m88ds3103+m88rs6000t`, and `si2168+si2157`.
  - Probe sequence: PCI enable -> MMIO map -> DMA mask -> hardware init -> I2C init -> TS ports -> IR -> optional MSI -> shared IRQ request.
- Dependencies:
  - DVB core/demux/dmxdev/net, rc-core, i2c-algo-bit, frontend/tuner modules, Linux workqueues and DMA APIs.
- Integration role:
  - Full-stack PCI media driver for SMI bridge cards; unlike SAA7164 it does direct register programming and bit-banged I2C rather than firmware RPC.
- Risks:
  - `disable_work_sync(&port->bh_work)` and `enable_and_queue_work(system_bh_wq, &port->bh_work)` are unusual helpers; correctness depends on newer kernel workqueue semantics.
  - `smi_add_i2c_client()` does not check for `ERR_PTR` from `i2c_new_client_device()`, only driver binding.
  - `smi_remove()` always calls `smi_ir_exit(dev)` even if `smi_ir_init()` failed in probe unwinding paths; probe does guard those paths, but lifecycle remains worth tracing.
  - EEPROM MAC reads always use `dev->i2c_bus[0]`; if board routing differs, MAC sourcing would be rigid.
- Study notes:
  - This file is the center of the smipcie driver; pair it with `smipcie.h` for register meanings and `smipcie-ir.c` for the IR side path.

## `sources/bpf-next/drivers/media/pci/smipcie/smipcie.h`
- Purpose: register map, device topology structs, and helper macros for the SMI PCIe driver.
- Important symbols/configuration:
  - Large MMIO register base/offset map for MSI, system control, IR, I2C, DTV, and DMA blocks.
  - Interrupt bit definitions like `DMA_A_CHAN0_DONE_INT`, `IR_X_INT`, `ALL_INT`.
  - DMA sizing constant `SMI_TS_DMA_BUF_SIZE = 1024 * 188`.
  - Device-model structs: `smi_cfg_info`, `smi_rc`, `smi_port`, `smi_dev`.
  - MMIO macros `smi_read`, `smi_write`, `smi_andor`, `smi_set`, `smi_clear` all assume a local `dev` variable.
- Dependencies:
  - Linux PCI/I2C/DMA/workqueue/media headers.
- Integration role:
  - Shared ABI/state header for `smipcie-main.c` and `smipcie-ir.c`.
- Risks:
  - Macro style shares the same “local variable must be named `dev`” fragility as the SAA7164 header.
  - Several struct fields are mutable pointers to config strings (`char *name`, `char *rc_map`) even though all visible instances are static constants.
- Study notes:
  - Use this file to decode the register-level intent of `smipcie-main.c`; it is the hardware contract.

## `sources/bpf-next/drivers/media/pci/solo6x10/Kconfig`
- Purpose: kernel build option for SOLO6010/SOLO6110 capture cards.
- Important symbols/configuration:
  - `config VIDEO_SOLO6X10` depends on `PCI`, `VIDEO_DEV`, `SND`, `I2C`.
  - Selects videobuf2 DMA backends, G.723 audio support pieces, bitreverse, and font support.
  - Help text identifies Bluecherry/Softlogic PCIe/Mini-PCI H.264 and MPEG-4 boards.
- Integration role:
  - Signals this is a combined video/audio/multi-function capture driver, not just DVB.
- Study notes:
  - Selected `FONT_8x16` matches OSD text rendering in `solo6x10-enc.c`.

## `sources/bpf-next/drivers/media/pci/solo6x10/Makefile`
- Purpose: build recipe for the SOLO6x10 driver family.
- Important symbols/configuration:
  - Links core, I2C, DMA/P2M, V4L2, TW28xx, GPIO, display, encoder, encoder-V4L2, G.723, and EEPROM objects into `solo6x10.o`.
  - Tied to `CONFIG_VIDEO_SOLO6X10`.
- Integration role:
  - Shows the driver is decomposed into several substantial subsystems beyond the subset shown here.
- Study notes:
  - The visible files here are only part of the full stack; probe/teardown in `solo6x10-core.c` references many of these missing objects.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-core.c`
- Purpose: central PCI probe/remove, interrupt handling, time synchronization, sysfs exposure, and subsystem lifetime management for SOLO6010/6110 devices.
- Important symbols/configuration:
  - Module params: `video_nr` for `/dev/video*` numbering and `full_eeprom` to allow dangerous full-EEPROM access.
  - `solo_set_time()` and `solo_timer_sync()` keep SOLO6110 device timers aligned to monotonic host time.
  - `solo_isr()` acknowledges all interrupt bits early, then fans out to P2M, I2C, video-in, encoder, and G.723 handlers.
  - `free_solo_dev()` tears down subdevices in reverse order before disabling interrupts and PCI state.
  - Sysfs attributes expose EEPROM, P2M timeouts, SDRAM size/layout, TW28xx presence, input map, and capture intervals; `sdram` is a binary sysfs file backed by P2M DMA reads.
  - `solo_pci_probe()` performs MMIO setup, chip variant detection, PLL/timer init, IRQ registration, I2C init, DMA engine setup, then initializes all subcomponents.
- Dependencies:
  - V4L2 device core, PCI, sysfs, ktime, and numerous local subsystems (`solo_p2m_*`, `solo_i2c_*`, `solo_v4l2_*`, `solo_enc_*`, `solo_g723_*`, etc.).
- Integration role:
  - This is the top-level lifecycle owner for the multi-function capture device.
- Risks:
  - `eeprom_store()` casts arbitrary sysfs input bytes to `u16 *`; alignment and endianness assumptions are explicit but blunt.
  - Sysfs EEPROM write access is powerful; `full_eeprom` is guarded only by a module param and warning text.
  - `solo_pci_remove()` retrieves `pci_get_drvdata(pdev)` as `struct v4l2_device *` and then `container_of` to `solo_dev`; that matches `v4l2_device_register()` usage only if PCI drvdata is set accordingly elsewhere.
- Study notes:
  - Follow the init order in `solo_pci_probe()` to understand dependencies among display, GPIO, TW28, V4L2, encoder, and audio blocks.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-disp.c`
- Purpose: configures video input/output/display and motion-detection regions for SOLO6x10 devices.
- Important symbols/configuration:
  - `solo_vin_config()` sets input timing, active regions, progressive settings, page buffering, and playback dimensions based on NTSC/PAL.
  - `solo_vout_config()` sets output timing, border/background colors, OSD cursor defaults, and enables supported channels.
  - Motion detection layout constants define threshold and flag areas in SDRAM.
  - `solo_dma_vin_region()` writes repeated 16-bit values into device SDRAM via P2M DMA.
  - `solo_set_motion_threshold()` / `solo_set_motion_block()` update per-channel threshold tables.
  - `solo_motion_config()` clears flag/cache tables and initializes default thresholds and motion registers.
- Dependencies:
  - Register macros and P2M DMA helper from the SOLO core.
- Integration role:
  - Establishes display path memory layout and motion-detection working areas used by other capture/encoding subsystems.
- Risks:
  - Comments acknowledge a “mystery 8k block” in motion memory layout, indicating partial reverse engineering.
  - Several geometry/timing values are hard-coded magic numbers.
- Study notes:
  - Pair with SDRAM layout macros from the missing `solo6x10.h`; many addresses here are derived from that memory map.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-eeprom.c`
- Purpose: bit-banged EEPROM access layer for SOLO6x10 boards.
- Important symbols/configuration:
  - Defines control bits (`EE_SHIFT_CLK`, `EE_CS`, `EE_DATA_WRITE`, `EE_DATA_READ`, `EE_ENB`) and command opcodes (`EE_EWEN_CMD`, `EE_WRITE_CMD`, `EE_READ_CMD`, etc.).
  - `solo_eeprom_cmd()` clocks out the command+address prefix.
  - `solo_eeprom_ewen()` toggles write-enable state and reads back return bits.
  - `solo_eeprom_read()` and `solo_eeprom_write()` implement 16-bit word transactions using the device EEPROM control register.
- Dependencies:
  - Uses `solo_reg_read/write()` and small delays; invoked by sysfs handlers in `solo6x10-core.c`.
- Integration role:
  - Provides board EEPROM read/write services, including MAC/config data exposure through sysfs.
- Risks:
  - Busy-wait style and raw register sequencing are timing-sensitive.
  - `solo_eeprom_write()` returns `!retval`, so success is encoded as `0`; callers must treat it like a status code, not bytes written.
- Study notes:
  - The code is close to a reference serial EEPROM protocol implementation; read it with the sysfs EEPROM hooks in core to understand user exposure.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-enc.c`
- Purpose: configures SOLO6x10 capture, MPEG/JPEG encoder, OSD, and per-channel JPEG quality state.
- Important symbols/configuration:
  - `solo_capture_config()` programs capture SDRAM base/bandwidth, scaling dimensions, OSD memory, and clears per-channel OSD buffers.
  - `solo_osd_print()` renders ASCII text into device OSD memory using the kernel `VGA8x16` font and `bitrev8()` for glyph packing.
  - JPEG quality helpers `solo_s_jpeg_qp()` / `solo_g_jpeg_qp()` manage packed per-channel 2-bit quality selections with a spinlock.
  - `solo_jpeg_config()` and `solo_mp4e_config()` set codec memory layout, watermark/encryption defaults, reference bases, and compression attributes.
  - `solo_enc_init()` and `solo_enc_exit()` enable/disable capture/compression registers per channel.
- Dependencies:
  - Kernel font subsystem, bitreverse helper, P2M DMA, and core register access.
- Integration role:
  - This is the hardware encoder-programming layer beneath higher-level V4L2 encoder nodes created elsewhere.
- Risks:
  - Many “undocumented” or magic register bits are set based on vendor/reference behavior.
  - OSD rendering depends on `find_font("VGA8x16")`; failure is handled, but the feature is tightly bound to that font.
  - Several DMA writes ignore return values during OSD clear/setup.
- Study notes:
  - The subset shows the hardware-programming side only; pair with `solo6x10-v4l2-enc.c` from the build list to understand user-facing control flow.

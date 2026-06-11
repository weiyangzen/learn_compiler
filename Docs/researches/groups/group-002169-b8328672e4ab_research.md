## `sources/bpf-next/drivers/media/pci/mantis/mantis_cards.c`
- **Purpose/integration:** Top-level PCI driver for Mantis DVB bridge boards. `mantis_pci_probe()` sequences PCI/MMIO setup, stream routing, I2C/MAC/DMA/DVB/IR/UART init; `mantis_irq_handler()` demuxes shared IRQ bits into CA GPIF events, UART work, DMA bottom-half work, and I2C wakeups; `mantis_pci_table[]` binds subsystem IDs to per-board `mantis_hwconfig` plus optional RC keymaps.
- **Risks/study notes:** Probe unwinding is explicit and order-sensitive. IRQ logic writes back `MANTIS_GPIF_STATUS` and `MANTIS_INT_STAT` directly, so register semantics matter. `ca = mantis->mantis_ca` is used in IRQ0 handling without a local null check. Board support is entirely table-driven, so the matching `vpXXXX_config` object is the next place to study.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_common.h`
- **Purpose/integration:** Shared core definitions for the Mantis stack: logging macro `dprintk`, MMIO helpers `mmread/mmwrite`, subsystem/vendor IDs, `MAKE_ENTRY()` for PCI ID table rows, and the main state containers `mantis_hwconfig`, `mantis_pci_drvdata`, and `mantis_pci`.
- **Risks/study notes:** `dprintk` assumes a local variable named `mantis`, so call sites are context-sensitive. `MAKE_ENTRY()` stores a pointer to a compound-literal `mantis_pci_drvdata`; at file-scope use this has static lifetime, but it is a subtle pattern. `mantis_mask_ints()`/`mantis_unmask_ints()` are the shared locking boundary for interrupt-mask register access.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_dma.c`
- **Purpose/integration:** Owns coherent DMA buffers and the bridge-side RISC program. `mantis_risc_program()` builds a looping write/IRQ descriptor chain over a 64 KiB buffer, `mantis_dma_start()` arms the hardware and unmasks `MANTIS_INT_RISCI`, and `mantis_dma_xfer()` feeds completed TS blocks into the DVB demux (`dvb_dmx_swfilter` or `_204`).
- **Risks/study notes:** Buffer geometry is fixed: 64 KiB total, four 16 KiB logical blocks, 2 KiB DMA transactions. `busy_block` comes from IRQ status high bits, so DMA correctness depends on that encoding matching `RISC_STATUS(line)`. There is no explicit bounds/assertion check that the generated RISC program still fits `PAGE_SIZE`; the comment documents the assumption.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_dma.h`
- **Purpose/integration:** Public DMA API for the rest of the Mantis driver: init/exit, start/stop, and the bottom-half worker entrypoint `mantis_dma_xfer()`.
- **Risks/study notes:** Thin declaration-only header; the real contract is in `mantis_dma.c` plus `mantis_pci` fields (`buf_cpu`, `risc_cpu`, `bh_work`, block indices).

## `sources/bpf-next/drivers/media/pci/mantis/mantis_dvb.c`
- **Purpose/integration:** Sets up the Linux DVB adapter/demux/dmxdev/frontend stack and couples streaming to bridge DMA. `mantis_dvb_start_feed()` starts DMA on first feed; `mantis_dvb_stop_feed()` stops it on last feed; `mantis_frontend_power()` and `mantis_frontend_soft_reset()` abstract per-board GPIO power/reset control.
- **Risks/study notes:** Frontend attach is delegated to `hwconfig->frontend_init`, so board files are critical. Feed counting is a plain increment/decrement on `mantis->feeds`; correctness relies on DVB core serialization. `disable_work_sync()` is used immediately after `INIT_WORK()`, so study expected workqueue semantics for this pattern if behavior seems odd.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_dvb.h`
- **Purpose/integration:** Exposes frontend power/reset helpers, DVB init/exit entrypoints, and the simple `enum mantis_power`.
- **Risks/study notes:** Header is straightforward; useful mainly as the interface boundary between generic core code and board/frontend code.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_evm.c`
- **Purpose/integration:** Host-interface/CA event manager. `mantis_hifevm_work()` interprets GPIF/CAM presence bits, signals EN50221 CAM insert/remove events, records smart-buffer completion state, and wakes CA waitqueues; `mantis_evmgr_init/exit()` hook this into PCMCIA and HIF layers.
- **Risks/study notes:** This file bridges interrupt-state captured in `mantis->gpif_status` with fresh register reads, so event ordering matters. CAM reset magic values (`0xdada0000`) are hardware-specific and effectively part of the ABI.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_hif.c`
- **Purpose/integration:** Implements GPIF host-interface memory/I/O read/write operations used by the CAM/PCMCIA layer. Key helpers are `mantis_hif_sbuf_opdone_wait()`, `mantis_hif_write_wait()`, and the `mantis_hif_read_*` / `write_*` functions that compose GPIF address/control bits and synchronize with waitqueues.
- **Risks/study notes:** Timeout handling looks suspect: `wait_event_timeout()` is checked against `-ERESTARTSYS`, but its normal timeout return is `0`, so actual timeouts may be misclassified. There is also mixed waitqueue + busy-poll logic, which makes HIF timing/debugging the main study area.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_hif.h`
- **Purpose/integration:** Small constant header defining HIF operation IDs (`MEMRD`, `MEMWR`, `IOMRD`, `IOMWR`).
- **Risks/study notes:** No functions are declared here; the operational interface actually lives in `mantis_link.h`.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_i2c.c`
- **Purpose/integration:** Bridge-local I2C adapter implementation for tuners/demods/EEPROM. `mantis_i2c_xfer()` supports a special byte-mode combined write/read path for certain boards and otherwise uses per-message `mantis_i2c_read()` / `mantis_i2c_write()` routines that program `MANTIS_I2CDATA_CTL` and poll interrupt-status bits.
- **Risks/study notes:** Transfers are busy-polled with up to `TRIALS` iterations and no sleep, so failure modes are CPU-expensive. The driver masks `MANTIS_INT_I2CDONE` interrupts and still polls status directly, making the IRQ wakeup path mostly unused here. Byte-mode activation depends on `hwconfig->i2c_mode`, so `vp3030_config` is the visible special case.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_i2c.h`
- **Purpose/integration:** Declares I2C init/exit and a couple of local flag macros (`I2C_STOP`, `I2C_READ`).
- **Risks/study notes:** The flag macros are not central in the visible implementation; most control bits come from `mantis_reg.h`.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_input.c`
- **Purpose/integration:** IR input glue built on rc-core. `mantis_input_init()` allocates/registers an `rc_dev`, derives device names from board model + PCI name, and maps incoming UART scancodes through `mantis_input_process()`.
- **Risks/study notes:** `rc_map_name` is optional and falls back to `RC_MAP_EMPTY`. `mantis_input_exit()` calls both `rc_unregister_device()` and `rc_free_device()`; ownership semantics are worth checking against the rc-core API used by this kernel version.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_input.h`
- **Purpose/integration:** Declares IR init/exit and scancode processing entrypoints.
- **Risks/study notes:** Include guard end comment says `__MANTIS_UART_H`, which is only a comment typo but a useful sign this header is minimal.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_ioc.c`
- **Purpose/integration:** Misc board-control helpers: EEPROM MAC read (`mantis_get_mac()`), GPIO bit twiddling (`mantis_gpio_set_bits()`), and stream routing between host interface and CAM (`mantis_stream_control()` toggling `MANTIS_BYPASS`).
- **Risks/study notes:** `mantis_get_mac()` reads and logs the EEPROM MAC but does not copy it into `mantis->mac_address`, so visible state retention is absent here. GPIO writes are done through `MANTIS_GPIF_ADDR`/`DOUT`, making those registers shared control points for power/reset and LNB/polarization helpers elsewhere.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_ioc.h`
- **Purpose/integration:** Declares GPIO address aliases `GPIF_A00..A14`, the `mantis_stream_control` enum, and prototypes for MAC/GPIO/stream-control helpers.
- **Risks/study notes:** The `power`/`reset` fields in per-board `mantis_hwconfig` are expressed using these `GPIF_Axx` constants.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_link.h`
- **Purpose/integration:** Shared CA/PCMCIA/HIF types. Defines smart-buffer states, `mantis_slot`, `mantis_ca`, CAM insertion states, and the public CA/HIF function prototypes used across `mantis_evm.c`, `mantis_pcmcia.c`, and `mantis_hif.c`.
- **Risks/study notes:** `mantis_ca` stores the waitqueues and work item that IRQ0/GPIF processing relies on; understanding CA behavior requires following this structure’s state fields (`hif_event`, `sbuf_status`, `slot_state`).

## `sources/bpf-next/drivers/media/pci/mantis/mantis_pci.c`
- **Purpose/integration:** Low-level PCI/MMIO/IRQ bring-up and teardown for Mantis. `mantis_pci_init()` enables the device, requires 32-bit coherent DMA, requests/maps BAR0, registers the shared IRQ, and stores drvdata; `mantis_pci_exit()` reverses that.
- **Risks/study notes:** This file is the hardware ownership boundary; everything above assumes `mantis->mmio` and IRQ registration succeed. `mantis->mantis_addr` is printed but never initialized in the visible code, so the log field is likely stale/unhelpful.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_pci.h`
- **Purpose/integration:** Declares low-level PCI init/exit helpers.
- **Risks/study notes:** Minimal interface header.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_pcmcia.c`
- **Purpose/integration:** CAM presence/jitter handling for the PCMCIA slot. `mantis_event_cam_plugin()` / `_unplug()` switch GPIF interrupt masks between plug-in/plug-out detection and update `slot_state`; `mantis_pcmcia_init()` detects initial presence and reports EN50221 CAM status.
- **Risks/study notes:** The code assumes jitter manifests as repeated same-state events and suppresses them via `slot_state`. Plug/unplug/reset magic values and GPIF mask toggling are tightly hardware-specific.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_reg.h`
- **Purpose/integration:** Register/bitfield ABI for the Mantis bridge: interrupt bits, DMA control, I2C control, GPIF/HIF/PCMCIA registers, and UART registers shared across the whole driver.
- **Risks/study notes:** This is the authoritative map for interpreting every `mmread/mmwrite` in the Mantis subtree. Some symbols are duplicated in different register contexts (`MANTIS_GPIF_PCMCIAREG`, `MANTIS_GPIF_PCMCIAIOM`), so callers must use the right register namespace.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_uart.c`
- **Purpose/integration:** UART-based remote-control receiver. `mantis_uart_init()` programs baud/parity/byte count from `hwconfig`, enables RX interrupt handling via `MANTIS_INT_IRQ1`, and `mantis_uart_work()` drains the FIFO and passes assembled scancodes to rc-core.
- **Risks/study notes:** IRQ1 is masked in the top-half and re-enabled only at the end of workqueue processing, so dropped wakeups would stall IR. `mantis_uart_read()` treats 6-bit chunks packed into a larger scancode; board-specific `bytes` in `hwconfig` determine that framing.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_uart.h`
- **Purpose/integration:** UART register offsets/bitfields plus enums for baud and parity used by `mantis_hwconfig`.
- **Risks/study notes:** `enum mantis_parity` order is `NONE, EVEN, ODD`, while the human-readable string table in `mantis_uart.c` is `NONE, ODD, EVEN`; that mismatch is worth verifying against actual register encoding.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp1033.c`
- **Purpose/integration:** Board support for VP-1033 DVB-S. Provides STV0299 init tables/config, a tuner `set_params` callback for address `0x61`, and `vp1033_frontend_init()` that powers/resets the board and attaches the demod frontend.
- **Risks/study notes:** The init table and symbol-rate programming are effectively hardware tuning data. `mantis->fe` is assigned only after attach succeeds; next study step is the external `stv0299` driver if tuning behavior matters.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp1033.h`
- **Purpose/integration:** Board ID constant `MANTIS_VP_1033_DVB_S` and exported `vp1033_config`.
- **Risks/study notes:** Thin board-ID/header pairing used by the PCI ID table.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp1034.c`
- **Purpose/integration:** Board support for VP-1034 DVB-S/DSS using `mb86a16`. Adds `vp1034_set_voltage()` that drives LNB polarization through GPIO bits 13/14 and a frontend attach path via `mb86a16_attach`.
- **Risks/study notes:** Voltage control is explicit GPIO sequencing plus a final `MANTIS_GPIF_DOUT` write; correctness depends on board wiring, not just demod API calls. `SEC_VOLTAGE_OFF` logs but does not actually change GPIO state.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp1034.h`
- **Purpose/integration:** Exports board ID, config object, and the voltage callback prototype.
- **Risks/study notes:** This is the only visible board header that also exposes a board-specific frontend operation (`vp1034_set_voltage`).

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp1041.c`
- **Purpose/integration:** Board support for VP-1041 DVB-S/S2. Contains large STB0899 demod initialization tables/config, STB6100 tuner config, optional LNBP21 attach, and `vp1041_frontend_init()` to power/reset and assemble the frontend chain.
- **Risks/study notes:** The register tables are the most ABI-sensitive content in the Mantis subset; small changes can break tuning. Note the TS mode comment (`TSOUT 0x69 /* 0x0d for CAM */`) as a hint that CAM routing interacts with transport output configuration.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp1041.h`
- **Purpose/integration:** Board and rebadged subsystem IDs (`SKYSTAR_HD2_10`, `_20`, `CINERGY_S2_PCI_HD`) plus exported `vp1041_config`.
- **Risks/study notes:** These constants are consumed directly by the PCI ID table in `mantis_cards.c`.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp2033.c`
- **Purpose/integration:** Board support for VP-2033 DVB-C with fallback attach to `tda10021` or `tda10023`, plus a CU1216 tuner programming callback and `read_pwm()` helper sourced from EEPROM/I2C address `0x50`.
- **Risks/study notes:** Frontend attach is dual-path and uses the same tuner callback afterward. `read_pwm()` silently falls back to `0x48` if the EEPROM read fails or returns `0xff`, so tuning can proceed with a guessed calibration value.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp2033.h`
- **Purpose/integration:** Board ID constant and exported config declaration for VP-2033.
- **Risks/study notes:** Minimal board-ID glue.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp2040.c`
- **Purpose/integration:** Very similar to VP-2033, but for VP-2040 / related retail variants. Provides CU1216 tuner programming, PWM EEPROM read, dual demod attach path, and exported `vp2040_config`.
- **Risks/study notes:** This file duplicates most VP-2033 logic; if behavior diverges in practice, the next step is comparing only the ID-table mapping and board-level wiring assumptions rather than the code path.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp2040.h`
- **Purpose/integration:** Board IDs for VP-2040, Terratec Cinergy C, and CableStar HD2, plus exported config declaration.
- **Risks/study notes:** Another direct dependency of `mantis_pci_table[]`.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp3030.c`
- **Purpose/integration:** Board support for VP-3030 DVB-T using `zl10353` and `tda665x`. It powers/resets differently from the other boards, attaches demod+tuner, and sets `i2c_mode = MANTIS_BYTE_MODE` in `vp3030_config`.
- **Risks/study notes:** VP-3030 is the visible consumer of the bridge’s byte-mode I2C fast path. Its reset/power sequence is custom enough that front-end bring-up issues likely start here rather than in generic DVB code.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp3030.h`
- **Purpose/integration:** Board ID constant and exported config for VP-3030.
- **Risks/study notes:** Minimal board glue.

## `sources/bpf-next/drivers/media/pci/mgb4/Kconfig`
- **Purpose/integration:** Kconfig entry for the Digiteq Automotive MGB4 driver. Declares PCI/V4L2/I2C/DMA/SPI/MTD/IIO/clock dependencies and selects core helpers such as `VIDEOBUF2_DMA_SG`, Xilinx I2C/SPI IP drivers, and AMD XDMA support.
- **Risks/study notes:** The selects show this driver is a composition layer over generic FPGA IP drivers rather than a monolithic implementation.

## `sources/bpf-next/drivers/media/pci/mgb4/Makefile`
- **Purpose/integration:** Lists the MGB4 object files and builds them into `mgb4.o` when `CONFIG_VIDEO_MGB4` is enabled.
- **Risks/study notes:** Useful map of the subsystem split: regs/core/vin/vout/sysfs/i2c/cmt/trigger/dma.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_cmt.c`
- **Purpose/integration:** Programs FPGA Clock Management Tile registers for input/output pixel-clock families. `mgb4_cmt_set_vout_freq()` picks the nearest supported frequency via `freq_srch()` and writes a 15-register sequence; `mgb4_cmt_set_vin_freq_range()` selects between two input clock ranges and writes 13 registers.
- **Risks/study notes:** The giant static tables are precomputed hardware values and effectively firmware ABI. `freq_srch()` returns nearest supported frequency rather than exact-match-only, so callers must tolerate quantization; the returned frequency is the authoritative value.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_cmt.h`
- **Purpose/integration:** Declares the CMT programming helpers and depends on `mgb4_vout.h`/`mgb4_vin.h` types.
- **Risks/study notes:** Interface is intentionally narrow: one output-frequency setter and one input-range setter.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_core.c`
- **Purpose/integration:** Main PCI probe/remove path for MGB4. It enables PCIe/MSI-X/64-bit DMA, instantiates an AMD XDMA platform device, maps MGB4 register regions, creates Xilinx SPI/I2C platform devices, exposes PCI sysfs/HWMON/debugfs, reads flash-backed serial/module information, and conditionally creates V4L2 input/output plus IIO trigger devices.
- **Risks/study notes:** This driver heavily reuses child platform devices and external subsystems, so lifetime/unwind correctness is the main complexity. Module-type detection is enforced against FPGA firmware type (`0xC4 >> 24`), which is an important runtime compatibility gate. `flashid` is global and used to synthesize unique MTD partition names.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_core.h`
- **Purpose/integration:** Core MGB4 state model. Defines hardware frequency, device counts, module-type macros (`MGB4_IS_*`, `MGB4_HAS_VOUT`), DMA channel bookkeeping, and the main `mgb4_dev` object that owns PCI, XDMA, mapped regs, child platform devices, MTD naming, I2C lock, debugfs, and instantiated video/IIO devices.
- **Risks/study notes:** Module-type macros decode `module_version >> 4`, so the low nibble is a revision and the high nibble is a family/type. `io_reconfig` is the global serialization bit used by sysfs and queue setup.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_dma.c`
- **Purpose/integration:** Generic DMAEngine wrapper on top of AMD XDMA channels. `mgb4_dma_transfer()` configures a channel, prepares an SG transfer, waits for completion, and terminates on timeout; `mgb4_dma_channel_init/free()` request and release named `c2h*`/`h2c*` channels.
- **Risks/study notes:** Completion objects are initialized once in channel init but not visibly reinitialized per transfer, so repeated transfers deserve scrutiny. Timeouts are hard-coded to 10 seconds. Channel naming must match the slave-map names created in `mgb4_core.c`.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_dma.h`
- **Purpose/integration:** Declares MGB4 DMA channel lifecycle and transfer helpers.
- **Risks/study notes:** Thin interface wrapper around the implementation above.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_i2c.c`
- **Purpose/integration:** Shared I2C utility layer for serializer/deserializer/extender devices. Supports both standard 8-bit SMBus access and custom 16-bit register-addressed transfers, plus masked writes and table-driven configuration via `mgb4_i2c_configure()`.
- **Risks/study notes:** The write helper only supports up to two payload bytes because of a fixed 4-byte local buffer, though all visible users write single bytes. Return-code normalization is clean: short transfers become `-EREMOTEIO`.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_i2c.h`
- **Purpose/integration:** Defines the generic `mgb4_i2c_client` wrapper, `mgb4_i2c_kv` config-table entries, and the public read/write/mask/configure helpers.
- **Risks/study notes:** This header is the shared abstraction boundary used by VIN, VOUT, core module detection, and sysfs reconfiguration code.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_io.h`
- **Purpose/integration:** Small shared helpers/constants for the video path: register-encoded error sentinel values, `MGB4_PERIOD()` timing macro, `mgb4_frame_buffer` wrapper, capability helpers `has_yuv*()`, and `pixel_size()` for DV timings.
- **Risks/study notes:** `pixel_size()` is actually total frame pixel count, not bytes-per-pixel, so the name is slightly misleading. The error sentinel range documents hardware queue semantics used by VIN/VOUT DMA workers.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_regs.c`
- **Purpose/integration:** Owns request/map/free of MMIO register windows for the MGB4 core video/CMT blocks.
- **Risks/study notes:** Very small but important ownership layer; map failures return `-EINVAL` for both region-request and ioremap failures, so caller logs are needed for detail.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_regs.h`
- **Purpose/integration:** `mgb4_regs` descriptor plus raw `mgb4_read_reg`/`write_reg` macros and the common `mgb4_mask_reg()` read-modify-write helper used throughout the subsystem.
- **Risks/study notes:** No explicit barriers beyond `ioread32/iowrite32`; all higher-level synchronization is external.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_sysfs.h`
- **Purpose/integration:** Central declarations for PCI/input/output sysfs attribute arrays, split by module family (FPDL3, GMSL3, GMSL1).
- **Risks/study notes:** Useful as a cross-file map of which sysfs groups exist, but contains no behavior.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_sysfs_in.c`
- **Purpose/integration:** Sysfs control surface for MGB4 input devices. Exposes read-only signal status/timing fields and writable live reconfiguration knobs such as OLDI lane width, color mapping, sync gaps, VIN frequency range, FPDL3 input width, and GMSL mode/stream/FEC settings.
- **Risks/study notes:** Many stores intentionally permit live-stream reconfiguration without queue locking; comments call that out, so runtime behavior depends on hardware tolerating mid-stream changes. Some attributes cross-check FPGA register state against I2C device state and fail on mismatch, which is valuable for debugging split-brain conditions.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_sysfs_out.c`
- **Purpose/integration:** Sysfs control surface for MGB4 output devices. It manages output source selection, timing/resolution knobs, porch/polarity values, color mapping, FPDL3 output width, and pixel-clock programming via `mgb4_cmt_set_vout_freq()`.
- **Risks/study notes:** `video_source_store()` is the most coordination-heavy path: it uses the global `io_reconfig` bit and checks every VIN/VOUT queue before rewiring loopback/source topology. Many setters bypass queue locking by design; source, size, and pclk changes do take stronger busy checks.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_sysfs_pci.c`
- **Purpose/integration:** Card-level sysfs attributes: module version/type, FPGA firmware version/type, and serial number formatting from cached `mgb4_dev` state or register `0xC4`.
- **Risks/study notes:** Pure reporting layer; useful starting point for correlating hardware/firmware/module mismatches exposed by probe.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_trigger.c`
- **Purpose/integration:** IIO trigger/buffer device for external event inputs synchronized to the same FPGA clock domain as video. It creates an `IIO_ACTIVITY` channel, uses XDMA user IRQ 11 as the trigger source, pushes register `0xA0` plus timestamp into the buffer, and acks/re-enables via `0xB4`.
- **Risks/study notes:** Trigger enable/disable is directly wired to XDMA user IRQ masking. The raw read path refuses access while the IIO buffer is enabled, so userspace modes are intentionally exclusive.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_trigger.h`
- **Purpose/integration:** Declares create/free helpers for the optional IIO trigger device.
- **Risks/study notes:** Minimal wrapper.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_vin.c`
- **Purpose/integration:** Full V4L2 capture implementation for MGB4 inputs. It configures deserializers, initializes FPGA input registers, requests XDMA user IRQs for frame-ready and signal-change paths, implements vb2 queueing + DMA workers, exposes DV timings/ioctls, and coordinates loopback mode so input queues can keep hardware running for output pass-through.
- **Risks/study notes:** This is the densest MGB4 file. Important study points are loopback helpers (`loopback_active`, `set_loopback_padding`), DMA work from queued hardware addresses, and the separation between detected timings (`get_timings`) and user-overridden timings (`vidioc_s_dv_timings`). Free path does not visibly `cancel_work_sync()` queued work before `kfree`, so teardown races are worth checking carefully.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_vin.h`
- **Purpose/integration:** Defines VIN register layout, per-input static config (`dma_channel`, IRQs, register offsets), and runtime `mgb4_vin_dev` state including v4l2/vb2 objects, timing/padding, deserializer client, and optional debugfs regset.
- **Risks/study notes:** The `regs` layout mirrors the FPGA input register block and is the key to reading `vin_cfg[]` in `mgb4_vin.c`.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_vout.c`
- **Purpose/integration:** Full V4L2 output implementation for MGB4 outputs. It configures serializers, initializes FPGA output registers and default CMT clocks, owns vb2 queue + DMA submission to output frame queues, exposes timing/format ioctls, and blocks userspace open when the output is in hardware loopback mode.
- **Risks/study notes:** Output timings are largely register/sysfs-driven: `vidioc_s_dv_timings()` just returns the current timings and does not apply the caller’s request. Like VIN, teardown does not visibly cancel pending work before free. `fh_open()`’s loopback rejection is central to the design: direct HW IN->OUT mode and userspace output streaming are mutually exclusive.

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_vout.h`
- **Purpose/integration:** Defines VOUT register layout, per-output static config, and runtime `mgb4_vout_dev` with v4l2/vb2 objects, current width/height/freq/padding, serializer client, and debugfs regset.
- **Risks/study notes:** The `freq` field stores the quantized clock actually chosen by the CMT layer, not necessarily the last requested frequency.

## `sources/bpf-next/drivers/media/pci/netup_unidvb/Kconfig`
- **Purpose/integration:** Kconfig entry for NetUP Universal DVB cards. Declares PCI/DVB/V4L2/I2C/SPI dependencies and selects the expected frontend/tuner/LNB helper drivers plus videobuf2 backends.
- **Risks/study notes:** The selects show this driver depends on multiple Sony/NetUP-related frontend components and CI support, but only the top-level config is visible here.

## `sources/bpf-next/drivers/media/pci/netup_unidvb/Makefile`
- **Purpose/integration:** Builds `netup-unidvb.o` from core, I2C, CI, and SPI objects and adds an include path to `drivers/media/dvb-frontends`.
- **Risks/study notes:** The `ccflags-y` include path is a useful clue that the core source likely includes frontend-private headers directly.

## `sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb.h`
- **Purpose/integration:** Primary shared header for the NetUP Universal DVB driver. It defines device identity/version constants, IRQ register offsets and bit meanings, hardware revisions, and the main per-subsystem state objects for DMA, I2C, CI, SPI integration, and the root `netup_unidvb_dev`.
- **Risks/study notes:** This header shows the driver architecture even without the `.c` files: dual frontends, two DMA engines, two I2C buses, two CI slots, and a dedicated workqueue. Register structs such as `netup_dma_regs` / `netup_i2c_regs` are only forward-declared here, so the next study step is the matching implementation files for actual register layout and flow.

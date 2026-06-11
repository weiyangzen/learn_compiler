## `sources/bpf-next/drivers/i2c/busses/i2c-nomadik.c`
- Purpose: AMBA I2C master driver for Nomadik/Ux500 IP, extended for Mobileye EyeQ5/EyeQ6H quirks. Core state lives in `struct nmk_i2c_dev`, with per-message state in `struct i2c_nmk_client`.
- Key symbols/config: register bitfield model (`I2C_CR`, `I2C_MCR`, `I2C_SR`, IRQ bits), `load_i2c_mcr_reg()`, `setup_i2c_controller()`, `read_i2c()/write_i2c()`, and `i2c_irq_handler()` implement FIFO-threshold, interrupt-driven transfers. OF properties: `clock-frequency`, `i2c-transfer-timeout-us`, and EyeQ5-only `mobileye,olb`.
- Dependencies/integration/risk: plugs into AMBA + `i2c_algorithm`, runtime PM, pinctrl, clk, and optional syscon/regmap for EyeQ5 speed programming. Important quirks are `has_32b_bus` access width handling and `vendor->has_mtdws`. Risk areas: timeout-heavy FIFO flush/init paths, partial-transfer error recovery via `init_hw()`, guessed FIFO depths in `vendor_*`, and complex repeated-start behavior tied to `MTDWS`.

## `sources/bpf-next/drivers/i2c/busses/i2c-npcm7xx.c`
- Purpose: full-featured Nuvoton NPCM7xx/8xx I2C controller driver supporting master, optional slave mode, FIFO, PEC/block SMBus semantics, recovery, and debug counters. `struct npcm_i2c` is a large software state machine spanning master/slave roles.
- Key symbols/config: timing tables (`smb_timing_*`), per-SoC data (`npxm7xx_i2c_data`, `npxm8xx_i2c_data`), banked register access, state handlers like `npcm_i2c_irq_handle_*`, `npcm_i2c_master_xfer()`, and recovery via `npcm_i2c_recovery_tgclk()`. OF supplies `clock-frequency`; syscon `nuvoton,sys-mgr` initializes segment routing.
- Dependencies/integration/risk: integrates with platform bus, clk, syscon/regmap, `i2c_adapter_quirks`, optional `CONFIG_I2C_SLAVE`, bus recovery, and debugfs counters. Highest-risk areas are the interrupt/state-machine complexity, FIFO threshold/LAST-bit handling, mixed master/slave reuse of hardware state, and recovery paths that depend on hardware line sampling and re-sync sequences.

## `sources/bpf-next/drivers/i2c/busses/i2c-nvidia-gpu.c`
- Purpose: minimal PCI I2C master driver for NVIDIA GPU Type-C/UCSI support, mainly to host a Cypress CCGx UCSI child over a small on-GPU I2C engine.
- Key symbols/config: fixed 100 kHz bus setup in `gpu_enable_i2c_bus()`, status polling in `gpu_i2c_check_status()`, bytewise write path plus limited `gpu_i2c_read()` using a 32-bit data register, and quirks restricting reads to 4 bytes.
- Dependencies/integration/risk: depends on PCI, runtime PM, and `i2c_new_ccgx_ucsi()` from `i2c-ccgx-ucsi.h`; software node `ccgx_node` injects device properties. Main risk is hardware limitation around implicit STOP/read semantics, reflected in `.max_read_len = 4` and combined-transfer constraints; probing is intentionally broad by PCI class and may bind hardware that only fails later.

## `sources/bpf-next/drivers/i2c/busses/i2c-ocores.c`
- Purpose: generic OpenCores/GRLIB I2C master driver with both IRQ and polling/atomic transfer paths. `struct ocores_i2c` tracks current message cursor and register-access variant.
- Key symbols/config: pluggable register accessors for 8/16/32-bit LE/BE and GRLIB merged-prescaler layout, transfer state machine in `ocores_process()`, timeout fallback via `ocores_process_timeout()`, and polling path `ocores_process_polling()`. DT knobs include `reg-shift`, deprecated `regstep`, `reg-io-width`, `clock-frequency`, and `opencores,ip-clock-frequency`.
- Dependencies/integration/risk: integrates as a platform driver with optional IRQ, optional clk, OF matching, and `xfer_atomic`. Risk points are the global `ocores_algorithm.xfer` mutation during probe, broken-IRQ compatibility path for SiFive FU540, and prescaler validation that rejects >10% clock mismatch.

## `sources/bpf-next/drivers/i2c/busses/i2c-octeon-core.c`
- Purpose: shared transfer engine for Cavium/Marvell Octeon/ThunderX/OCTEONTX2 TWSI controllers, covering low-level controller mode, high-level controller (HLC), and optional block mode.
- Key symbols/config: interrupt wait helpers (`octeon_i2c_wait()`, `octeon_i2c_hlc_wait()`), status decoding in `octeon_i2c_check_status()`, low-level `octeon_i2c_start/read/write/stop()`, HLC fast paths for <=8-byte/simple combined ops, and block FIFO helpers for larger HLC transfers.
- Dependencies/integration/risk: relies on callbacks and CSR layout from `i2c-octeon-core.h`, plus generic I2C recovery. Major study points are dual-mode operation (`hlc_enabled`, `block_enabled`), broken-IRQ auto-detection switching to polling, and the many message-shape guards that decide between HLC and manual byte protocol.

## `sources/bpf-next/drivers/i2c/busses/i2c-octeon-core.h`
- Purpose: shared hardware contract for the Octeon driver family: opcode encodings, status codes, register offsets, recovery hooks, and the central `struct octeon_i2c`.
- Key symbols/config: `SW_TWSI_*` command fields, `STAT_*` hardware states, TWSI interrupt/mode bits, indirect CSR helpers (`octeon_i2c_reg_read/write`, `octeon_i2c_writeq_flush()`), and `octeon_i2c_recovery_info` declaration.
- Dependencies/integration/risk: included by both shared core and platform glue; assumes 64-bit raw CSR accesses and a PCI-based helper for `octeon_i2c_is_otx2()`. Important study note: much of the “register access” is indirect through `SW_TWSI`, so read/write helpers are part of the ABI, not convenience wrappers.

## `sources/bpf-next/drivers/i2c/busses/i2c-octeon-platdrv.c`
- Purpose: platform-driver wrapper that instantiates the Octeon shared core, wires interrupts, chooses CN78xx-style dual-IRQ handling, sets frequency, and registers the adapter.
- Key symbols/config: interrupt enable/disable variants (`octeon_i2c_int_enable78`, `octeon_i2c_hlc_int_enable78`), probe-time register offsets, DT `clock-frequency`/legacy `clock-rate`, and adapter setup with recovery info.
- Dependencies/integration/risk: depends on the shared core APIs and Octeon platform clock helper `octeon_get_io_clock_rate()`. Risk areas are IRQ reference counting with atomics, CN78xx split IRQ topology, and legacy-model detection (`OCTEON_IS_MODEL(OCTEON_CN38XX)`) used to trigger broken-IRQ detection.

## `sources/bpf-next/drivers/i2c/busses/i2c-omap.c`
- Purpose: large TI OMAP I2C master driver spanning multiple IP revisions, FIFO/no-FIFO modes, IRQ and polling xfers, bus recovery, runtime PM, mux/pinctrl integration, and silicon errata handling.
- Key symbols/config: revision-specific register maps, `struct omap_i2c_dev`, clock/init logic in `omap_i2c_init()`, transfer core `omap_i2c_xfer_msg()/omap_i2c_xfer_common()`, threaded IRQ data mover `omap_i2c_xfer_data()`, and errata helpers `i207`/`i462`. OF matches select per-SoC flags; `clock-frequency` sets bus rate.
- Dependencies/integration/risk: integrates with platform bus, runtime PM, pinctrl, mux, generic bus recovery, and optional board-provided wakeup-latency hooks. Risk is concentrated in revision-dependent behavior, `bb_valid` bus-state heuristics after reset in multimaster scenarios, FIFO threshold programming, and errata-driven special sequencing for start/stop and TX underrun windows.

## `sources/bpf-next/drivers/i2c/busses/i2c-opal.c`
- Purpose: firmware-backed I2C adapter that translates Linux I2C/SMBus requests into asynchronous OPAL firmware calls instead of touching hardware directly.
- Key symbols/config: `i2c_opal_send_request()`, `i2c_opal_xfer()`, `i2c_opal_smbus_xfer()`, and `i2c_opal_translate_error()`; requests are expressed through `struct opal_i2c_request` using physical buffer addresses.
- Dependencies/integration/risk: depends on OPAL async token/message APIs, OF `ibm,opal-id`, and firmware presence (`FW_FEATURE_OPAL`). Risk areas are the narrow supported combined-message model, use of `__pa()` on buffers, and tight coupling to firmware return semantics rather than controller-visible bus state.

## `sources/bpf-next/drivers/i2c/busses/i2c-owl.c`
- Purpose: Actions Semi Owl SoC I2C master driver with FIFO-based transfers, interrupt and atomic/polling modes, and limited combined write-then-read support.
- Key symbols/config: controller reset/FIFO reset, clock divider setup in `owl_i2c_set_freq()`, transfer worker `owl_i2c_xfer_common()`, IRQ-side FIFO draining/filling in `owl_i2c_xfer_data()`, and adapter quirks capping lengths and combined-message form.
- Dependencies/integration/risk: uses platform resources, clk, OF `clock-frequency`, and an interrupt completion model guarded by a spinlock. Risks include ambiguous FIFO status naming/semantics, manual repeated-start command construction, timeout/stop recovery on failure, and support limited to 100 kHz or 400 kHz only.

## `sources/bpf-next/drivers/i2c/busses/i2c-parport.c`
- Purpose: bit-banged I2C over legacy parallel ports, parameterized by adapter wiring templates. It is essentially a bridge from parport GPIO-like lines into `i2c-algo-bit`.
- Key symbols/config: `struct adapter_parm` table describes per-adapter line mappings/inversions, unified `line_set()/line_get()`, and attach/detach logic registering an `i2c_adapter` per matched parport. Module params `parport[]` and `type` select ports and cable type.
- Dependencies/integration/risk: depends on parport core, `i2c-algo-bit`, and optional SMBus alert via `i2c_new_smbus_alert_device()`. Main risk is that behavior is entirely wiring-template-driven and global `type` applies to all attached ports; incorrect template selection will silently produce bad bus signaling.

## `sources/bpf-next/drivers/i2c/busses/i2c-pasemi-core.c`
- Purpose: shared PA Semi SMBus/I2C transaction engine for both PCI and non-PCI wrappers, using TX/RX FIFOs, status polling or IRQ completion, and both raw I2C and SMBus command emulation.
- Key symbols/config: controller/FIFO reset in `pasemi_reset()`, pre-transfer sanitation `pasemi_smb_clear()`, completion wait `pasemi_smb_waitready()`, raw I2C path `pasemi_i2c_xfer_msg()/pasemi_i2c_xfer()`, and SMBus opcode builder `pasemi_smb_xfer()`.
- Dependencies/integration/risk: integrates through `struct pasemi_smbus` from the header and exports common probe/IRQ helpers. Risk points are extensive manual FIFO programming, hardware-revision-sensitive `CTL_EN` behavior, read-after-length handling for block SMBus commands, and aggressive reset on any unexpected status.

## `sources/bpf-next/drivers/i2c/busses/i2c-pasemi-core.h`
- Purpose: minimal shared definition file for the PA Semi driver family.
- Key symbols/config: `struct pasemi_smbus` stores device, adapter, MMIO base, clock divider, hardware revision, IRQ usage, and completion; exposes `pasemi_i2c_common_probe()` and `pasemi_irq_handler()`.
- Dependencies/integration/risk: acts as the narrow ABI between common core and bus-specific wrappers. Study note: most controller semantics are intentionally hidden in the core C file; the header mostly formalizes ownership and lifecycle glue.

## `sources/bpf-next/drivers/i2c/busses/i2c-pasemi-pci.c`
- Purpose: PCI frontend for the PA Semi SMBus core, mapping BAR0 I/O space, selecting default 100 kHz divider, and delegating nearly all behavior to `pasemi_i2c_common_probe()`.
- Key symbols/config: `pasemi_smb_pci_probe()`, PCI ID table `{ 0x1959, 0xa003 }`, and special-case `PASEMI_HW_REV_PCI` because old PCI variants lack a revision register.
- Dependencies/integration/risk: depends on PCI resource shape being I/O-space backed and on the shared core for registration and transfer logic. Low local complexity; most risk is inherited from the core plus assumptions about BAR type and fixed divider choice.

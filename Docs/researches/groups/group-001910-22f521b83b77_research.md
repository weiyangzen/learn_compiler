## `sources/bpf-next/drivers/i2c/busses/i2c-imx.c`
- Purpose: full-featured Linux I2C adapter driver for Freescale/NXP i.MX-family controllers, covering multiple SoC variants, master transfers, optional target/slave mode, DMA, runtime PM, ACPI/OF matching, and bus recovery.
- Important symbols/config: `struct imx_i2c_struct` is the central per-controller state; `struct imx_i2c_hwdata` abstracts SoC differences (`regshift`, divider tables, IRQ-clear semantics, enable semantics, erratum `has_err007805`); transfer paths split across PIO/IRQ state machine (`enum imx_i2c_state`), atomic polling, and DMA (`DMA_THRESHOLD`, `DMA_TIMEOUT`).
- Dependencies/integration: hooks into `i2c_algorithm`, `pm_runtime`, `clk` notifier, DT/ACPI/platform IDs, optional DMA engine channels `"tx"`/`"rx"`, optional pinctrl-backed bus recovery, and Linux I2C slave event callbacks.
- Risks/study notes: a lot of behavior is SoC-semantic-sensitive (`W0C` vs `W1C`, inverted enable bit on VF610); master/slave sharing is lock/timer-driven and subtle; timeout/restart ordering around STOP generation is hardware-specific; in `i2c_imx_xfer_common()` the block-read check uses `msgs->flags` instead of `msgs[i].flags`, worth verifying as a possible current-message bug.

## `sources/bpf-next/drivers/i2c/busses/i2c-iop3xx.c`
- Purpose: Intel XScale IOP3xx/IXP46x controller-mode I2C driver using an interrupt-assisted but mostly synchronous algorithm layer.
- Important symbols/config: `struct i2c_algo_iop3xx_data` carries MMIO base, waitqueue, GPIO descriptors, and interrupt status latches; helpers split into reset/enable, `iop3xx_i2c_wait_*`, byte-level read/write, and message-level `iop3xx_i2c_handle_msg()` / `iop3xx_i2c_xfer()`.
- Dependencies/integration: relies on `i2c-iop3xx.h` register definitions, platform resources/IRQ, optional GPIO descriptors `"scl"`/`"sda"` for the documented GPOD quirk, and registers a numbered adapter with `I2C_CLASS_HWMON`.
- Risks/study notes: this is a byte-at-a-time driver with many 1-second waits, so throughput is limited; it explicitly refuses self-addressing (`MYSAR`) due to hardware latchup; cleanup is older/manual (`ioremap`, `request_mem_region`, raw `kfree`), so lifetime/error paths deserve close reading when modifying.

## `sources/bpf-next/drivers/i2c/busses/i2c-iop3xx.h`
- Purpose: private register map, bit definitions, error codes, offsets, and per-adapter data structure for `i2c-iop3xx.c`.
- Important symbols/config: control/status bits (`IOP3XX_ICR_*`, `IOP3XX_ISR_*`), offsets (`CR_OFFSET`..`BMR_OFFSET`), fixed IO window size, synthetic error bases (`I2C_ERR_BERR`, `I2C_ERR_ALD`), and `struct i2c_algo_iop3xx_data`.
- Dependencies/integration: consumed directly by the C driver; GPIO fields in the struct match the enable-sequence workaround described in comments.
- Risks/study notes: comments encode hardware behavior that is easy to miss in code review, especially GPOD clearing before enable and the meaning of `GCD`; the custom negative error scheme is local to this driver and not generic Linux errno.

## `sources/bpf-next/drivers/i2c/busses/i2c-isch.c`
- Purpose: Intel SCH SMBus host driver exposing SMBus transactions through port-mapped registers.
- Important symbols/config: `struct sch_i2c` holds adapter plus mapped SMBus base; `sch_access()` translates Linux SMBus transaction types into controller register programming; `sch_transaction()` starts and polls completion with `read_poll_timeout`.
- Dependencies/integration: platform driver on `"isch_smbus"`, uses `IORESOURCE_IO` plus `devm_ioport_map`, implements only `.smbus_xfer`, and advertises SMBus quick/byte/word/block support.
- Risks/study notes: this is SMBus-only, not generic I2C message transfer; clock divider auto-initialization depends on module param `backbone_speed`; block-length validation is explicit on read and write, so caller-visible failures can come from malformed target responses.

## `sources/bpf-next/drivers/i2c/busses/i2c-ismt.c`
- Purpose: Intel SMBus Message Transport (iSMT) PCI driver using hardware descriptors, DMA-mapped payload buffers, and completion interrupts.
- Important symbols/config: `struct ismt_desc` is the hardware ABI; `struct ismt_priv` owns the descriptor ring, DMA buffers, interrupt completion, and PCI BAR; `ismt_access()` maps each SMBus protocol to descriptor fields and DMA direction.
- Dependencies/integration: PCI-only, uses coherent DMA for descriptors/logs, MSI preferred with INTx fallback, `smbus_xfer` only, ACPI companion propagation, and exposes broad SMBus functionality including PEC and block process call.
- Risks/study notes: descriptor status decoding in `ismt_process_desc()` is critical for error semantics; data staging uses an aligned temporary buffer inside `priv->buffer`; maximum protocol support is SMBus-centric, so raw combined I2C message semantics are absent.

## `sources/bpf-next/drivers/i2c/busses/i2c-jz4780.c`
- Purpose: Ingenic JZ4780/X1000 I2C controller driver using FIFO-based interrupt-driven transfers with SoC-specific FIFO size and STOP handling.
- Important symbols/config: `struct jz4780_i2c` tracks current read/write buffers, FIFO progress counters, completion, and matched `ingenic_i2c_config`; clock/timing programming lives in `jz4780_i2c_set_speed()`.
- Dependencies/integration: platform/DT driver with per-compatible config data, enabled clock, IRQ-driven transfer engine, and generic `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`.
- Risks/study notes: read path carefully balances RX drain vs queued read commands to avoid FIFO overrun; X1000 differs in STOP encoding (`X1000_I2C_DC_STOP`) and SDA hold register location; cleanup/reset sequencing is nontrivial and likely the first place to inspect for stuck-bus regressions.

## `sources/bpf-next/drivers/i2c/busses/i2c-k1.c`
- Purpose: SpacemiT K1 SoC I2C driver with normal interrupt-driven transfers plus atomic/PIO fallback for `xfer_atomic`.
- Important symbols/config: `struct spacemit_i2c_dev` tracks current message list, byte progress, transfer state machine, completion, and `use_pio`; `spacemit_i2c_init()`, `spacemit_i2c_start()`, and `spacemit_i2c_handle_state()` drive the controller.
- Dependencies/integration: DT/platform driver, two clocks (`func`, `bus`), optional reset control, register polling helpers for PIO/atomic mode, and explicit bus reset logic using `IBMR`/`IRCR`.
- Risks/study notes: this driver mixes interrupt and polling semantics, so state transitions must stay consistent across both; timeout calculation is per-message and frequency-derived; bus recovery is controller-specific and can reset clocks up to 9 times when SDA/SCL look stuck.

## `sources/bpf-next/drivers/i2c/busses/i2c-keba.c`
- Purpose: KEBA FPGA I2C controller driver with a hardware semaphore (`IN_USE`) and optional direct-control bus recovery logic.
- Important symbols/config: `struct ki2c` owns MMIO base, adapter, auxiliary-device context, and a table of auto-created child clients; transfer helpers are explicit start/repeated-start/read/write/stop sequences.
- Dependencies/integration: auxiliary bus (`keba.i2c`), KEBA-specific auxdev metadata (`struct keba_i2c_auxdev`), optional direct-control capability bits (`KI2C_CAPABILITY_DC`), and dynamic client registration via `i2c_new_scanned_device()`.
- Risks/study notes: repeated start is intentionally limited to reads; bus reset can be bitwise or bytewise, with bytewise recovery explicitly unsafe for some EEPROM failure cases; the controller is shared with “non Linux processors”, so semaphore behavior is part of correctness, not just performance.

## `sources/bpf-next/drivers/i2c/busses/i2c-kempld.c`
- Purpose: Kontron KEMPLD I2C bus driver layered on an MFD/PLD register block, implemented as a polled controller-side state machine.
- Important symbols/config: `struct kempld_i2c_data` tracks current message list, byte position, state enum, and whether hardware was already active; `kempld_i2c_process()` advances the transaction from address through read/write/stop.
- Dependencies/integration: depends on the `kempld` MFD API and shared PLD mutex, supports bus-frequency and mux behavior via module params, and registers a numbered adapter with optional fixed bus number.
- Risks/study notes: the state machine is sensitive to NACK/arbitration-lost transitions and uses repeated short sleeps until a 1-second timeout; initialization computes prescaler differently for `spec_major == 1`; suspend/resume reprogram controller state rather than preserving it.

## `sources/bpf-next/drivers/i2c/busses/i2c-ljca.c`
- Purpose: USB-backed Intel La Jolla Cove Adapter I2C driver that marshals I2C operations into LJCA firmware commands.
- Important symbols/config: `struct ljca_i2c_rw_packet` is the on-wire command format; `ljca_i2c_dev` holds reusable 60-byte request/response buffers; helpers implement raw `INIT/START/READ/WRITE/STOP`.
- Dependencies/integration: auxiliary driver on `usb_ljca.ljca-i2c`, built on `ljca_transfer()`, uses platform-provided `ljca_i2c_info`, sets adapter quirks to disallow zero-length transfers and cap read/write length to firmware packet size.
- Risks/study notes: each Linux `i2c_msg` is executed as an independent START...STOP sequence, so multi-message repeated-start semantics are not preserved across messages; transfer lengths are limited by the fixed USB packet buffer; error validation is mostly response length/id matching.

## `sources/bpf-next/drivers/i2c/busses/i2c-lpc2k.c`
- Purpose: NXP LPC2xxx/LPC17xx-style controller-mode I2C driver using the hardware status-code state machine and IRQ-driven message progression.
- Important symbols/config: `struct lpc2k_i2c` stores current `i2c_msg`, status, waitqueue, and last-message flag; `i2c_lpc2k_pump_msg()` is the core status decoder keyed on documented controller states (`M_START`, `MX_ADDR_W_ACK`, `MR_DATA_R_ACK`, etc.).
- Dependencies/integration: DT/platform driver with clock-derived duty-cycle programming, IRQ requested then normally disabled until a transfer starts, and suspend/resume that simply toggles the clock and resets the block.
- Risks/study notes: handling of `I2C_M_NOSTART` and repeated messages is explicit and worth tracing when debugging combined transfers; arbitration-clear logic forces STOP then polls for idle; unexpected status codes collapse to `-EIO`, so field debugging usually starts from the captured `I2STAT` value.

## `sources/bpf-next/drivers/i2c/busses/i2c-ls2x.c`
- Purpose: Loongson LS2K/LS7A controller-mode I2C driver built around byte-at-a-time interrupt completions and firmware-provided bus timing.
- Important symbols/config: `struct ls2x_i2c_priv` contains adapter, MMIO base, parsed `i2c_timings`, and a command completion; `ls2x_i2c_adjust_bus_speed()` programs the 16-bit prescaler bytewise, and `ls2x_i2c_xfer_one()` sequences start/tx/rx/stop.
- Dependencies/integration: platform driver for DT or ACPI (`LOON0004`), completion-based IRQ handler, `i2c_parse_fw_timings()` plus `i2c_acpi_find_bus_speed()`, and runtime PM hooks that just disable/restore interrupts and reinit.
- Risks/study notes: timing register accesses must stay byte-sized per the comment; timeout or STOP failure forces `ls2x_i2c_init()` reinitialization; this is controller-only and fairly minimal, so missing advanced features are by design.

## `sources/bpf-next/drivers/i2c/busses/i2c-mchp-pci1xxxx.c`
- Purpose: Microchip PCI1xxxx PCIe SMBus/I2C adapter driver using a buffer-master/DMA-like engine, layered interrupts, and explicit bus timing programming.
- Important symbols/config: `struct pci1xxxx_i2c` holds completion state, BAR base, frequency, and transfer flags; initialization programs many timing/control registers (`BUS_CLK_*`, `DATA_TIMING_*`, `TO_SCALING_*`); transfers are chunked through `SMBUS_MST_BUF` with max 128-byte pieces.
- Dependencies/integration: PCI driver using BAR0 MMIO, MSI/legacy IRQ via generic PCI APIs, SMBALERT wake support in suspend/resume, adapter quirks `I2C_AQ_NO_ZERO_LEN`, and fairly broad SMBus/I2C functionality advertising.
- Risks/study notes: read/write engines are complex and highly register-protocol-specific; STOP behavior depends on per-message flags and chunk boundaries; NAK paths often map to timeout-style failures, so error-code interpretation may not be very granular; system-lock acquisition (`SMB_GPR_LOCK_REG`) can affect frequency setup.

## `sources/bpf-next/drivers/i2c/busses/i2c-meson.c`
- Purpose: Amlogic Meson token-based I2C master driver where transfers are encoded into hardware token lists and processed in 8-byte chunks.
- Important symbols/config: `struct meson_i2c` tracks current message, position/count, token buffers, and completion; token enums (`TOKEN_START`, `TOKEN_SLAVE_ADDR_*`, `TOKEN_DATA[_LAST]`, `TOKEN_STOP`) model the controller ABI; SoC-specific clock divider setup is abstracted via `struct meson_i2c_data`.
- Dependencies/integration: platform/DT driver with clock input, IRQ plus `xfer_atomic` polling path, firmware-timing parsing, and compatible-specific clock divider callbacks for Meson6 vs GXBB/AXG.
- Risks/study notes: chunking is limited to 8 data bytes at a time, so large messages depend on repeated token programming; correctness depends on IRQ/poll completion clearing `REG_CTRL_START` and harvesting read data at the right time; `I2C_M_IGNORE_NAK` is wired into controller ACK-ignore behavior and can materially change bus error handling.

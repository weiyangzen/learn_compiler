## `sources/bpf-next/drivers/tty/serial/icom.c`
- Purpose: PCI `uart_driver` for IBM iSeries ICOM adapters. It owns adapter discovery, firmware download, DMA buffer setup, interrupt dispatch, and the `uart_ops` bridge to serial-core.
- Important symbols/config: `struct icom_adapter`, `struct icom_port`, `struct func_dram`, `struct statusArea`; firmware names `icom_call_setup.bin`, `icom_res_dce.bin`, `icom_asc.bin`; port-state bits like `ICOM_PORT_ACTIVE`; async format/baud mapping via `icom_acfg_baud[]`; MMIO control/int mask tables `start_proc`, `stop_proc`, `int_mask_tbl`.
- Dependencies: PCI core, serial-core, tty flip buffer, coherent DMA, firmware loader, MMIO register access. Hardware-facing logic depends on little-endian DMA descriptors (`__le16/__le32`) and fixed shared-memory layouts in `func_dram`/`statusArea`.
- Integration role: `icom_probe()` enables the PCI function, selects adapter layout, maps BAR0, requests IRQ, allocates per-port DMA rings/buffers, then registers each active port with `uart_add_one_port()`. Runtime paths are `icom_open`/`icom_close`, `icom_set_termios`, RX/TX interrupt handling, and adapter teardown through `kref`.
- Risks: several visible sharp edges. `check_modem_status()` uses a function-static `old_status`, so modem delta tracking is shared across all ports/adapters. `icom_alloc_adapter()` adds to the list using `cur_adapter_entry` after the traversal, which is unsafe when the list is empty. `icom_tx_empty()` appears inverted because it returns `TIOCSER_TEMT` when `SA_FLAGS_READY_TO_XMIT` is set. Firmware startup/error handling is stateful and timing-sensitive; failures leave ports disabled until reopened.
- Study notes: follow the lifecycle `get_port_memory()` -> `load_code()` -> `icom_startup()` -> `icom_set_termios()` -> `icom_interrupt()`. The hardware model is “CPU fills DMA descriptors in shared RAM; adapter firmware consumes them”. The receive path also synthesizes breaks from frame-error-plus-zero-byte.

## `sources/bpf-next/drivers/tty/serial/imx.c`
- Purpose: full serial driver for Freescale/NXP i.MX UARTs, covering normal tty operation, DMA RX/TX, modem control, RS485, console, polling, and PM suspend/resume.
- Important symbols/config: dense register/bitfield map (`UCR1..USR2`, `UFCR`, `UTS`), `struct imx_port`, SoC typing via `struct imx_uart_data` and DT match table, TX state machine `enum imx_tx_state`, DMA tuning constants `TXTL_*`, `RXTL_*`, `RX_DMA_*`, and RS485 capability table `imx_rs485_supported`.
- Dependencies: platform bus, OF matching, clock framework (`ipg`/`per` clocks), serial-core, tty, DMAEngine, GPIO modem-control helpers (`serial_mctrl_gpio.h`), hrtimers, timers, pinctrl, PM core. This file is tightly coupled to serial-core semantics and i.MX register behavior.
- Integration role: `imx_uart_probe()` reads DT capabilities, maps registers/IRQs, initializes clocks/GPIOs/RS485 policy, and registers a `uart_port`. Runtime splits between PIO IRQ flow (`imx_uart_int`) and DMA flow (`imx_uart_dma_*`). Console support and PM hooks are embedded in the same driver.
- Risks: very stateful concurrency. TX behavior depends on `tx_state`, DMA flags, IRQ enable bits, and hrtimers; shutdown has explicit waiting to avoid leaving RS485 RTS asserted. RX flood mitigation (`imx_uart_check_flood()`) intentionally soft-resets hardware after repeated suspicious `0xff` receives, which is safe-oriented but intrusive. The driver has many order-dependent register writes; comments explicitly warn that wrong sequencing can cause RX exceptions or corrupt transfers.
- Study notes: read in layers: hardware access helpers, RX/TX core, DMA helpers, startup/shutdown, termios/RS485, console, then PM. The file’s most important design theme is masking raw status by enabled interrupt sources before acting, to avoid touching RX/TX paths that are currently owned by DMA or disabled.

## `sources/bpf-next/drivers/tty/serial/imx_earlycon.c`
- Purpose: minimal early console for i.MX UART before the full driver is available.
- Important symbols/config: only `URTX0`, `IMX21_UTS`, `UTS_TXFULL`; setup entrypoint `imx_console_early_setup`; OF registrations for `fsl,imx6q-uart` and `fsl,imx21-uart`.
- Dependencies: earlycon framework, `uart_console_write()`, relaxed MMIO accessors. No clock, IRQ, DMA, or tty runtime logic is present here.
- Integration role: installs `con->write` so boot-time printk can busy-wait on TX FIFO space and write bytes directly to the mapped UART.
- Risks: transmit-only and polling-only. It assumes `membase` is valid and the UART is already sufficiently usable; there is no register reprogramming, error handling, or synchronization beyond spin-waiting for FIFO space.
- Study notes: this is intentionally tiny; it mirrors the full driver’s console putchar logic but strips everything down to “wait until not full, write byte”.

## `sources/bpf-next/drivers/tty/serial/ip22zilog.c`
- Purpose: serial-core driver for SGI IP22 Zilog 8530 channels, including tty handling and optional console support.
- Important symbols/config: `struct uart_ip22zilog_port`, register shadow array `curregs[NUM_ZSREGS]`, channel flags like `IP22ZILOG_FLAG_TX_ACTIVE`/`_REGS_HELD`, register load path `__load_zsregs()`, receive/transmit/status handlers, and hardware settle-delay macros `ZSDELAY()`/`ZSDELAY_LONG()`.
- Dependencies: platform bus, serial-core, tty flip buffer, sysrq/console, SGI/IP22 platform headers, and the register definitions/layout in `ip22zilog.h`. Correctness depends on software delays after MMIO accesses.
- Integration role: `ip22zilog_probe()` maps the shared Zilog layout, prepares two `uart_port`s (channel A/B), installs a shared IRQ, and registers both ports. Runtime is interrupt-driven with manual per-register programming and deferred register reloads when TX is active.
- Risks: hardware access is timing-sensitive; many helpers require `port.lock` plus IRQs disabled. `ip22zilog_status_handle()` compares modem bits with `((status ^ prev_status) ^ DCD/CTS)`, which is non-obvious and worth rechecking. Removal does not free the IRQ requested in probe, suggesting lifecycle asymmetry. Console special-casing also means startup/shutdown paths differ materially from normal tty open/close.
- Study notes: the core pattern is “shadow registers in software, push to hardware when safe”. Study `ip22zilog_convert_to_zs()` plus `__load_zsregs()` to understand how termios maps onto Z8530 register programming.

## `sources/bpf-next/drivers/tty/serial/ip22zilog.h`
- Purpose: hardware ABI header for the IP22 Zilog driver: register layout, endian-sensitive channel struct, baud/divisor macros, and Z8530 register/bit definitions.
- Important symbols/config: `struct zilog_channel`, `struct zilog_layout`, `NUM_ZSREGS`, `BPS_TO_BRG()`/`BRG_TO_BPS()`, WR/RR register numbers `R0..R15`, and all control/status bit definitions used by the driver.
- Dependencies: only `asm/byteorder.h` for layout selection; otherwise it is a pure register-definition header consumed by `ip22zilog.c`.
- Integration role: defines the binary contract between the driver and the IP22 Zilog MMIO block, including channel ordering and access alignment.
- Risks: this file bakes in endian-specific packing and many magic register constants; any mismatch with platform wiring would break the driver globally. Because the driver shadows raw register bytes, these constants are effectively part of its serialized hardware state.
- Study notes: use this header as the map while reading `__load_zsregs()`, interrupt decoding via RR3, and modem/error handling via RR0/RR1.

## `sources/bpf-next/drivers/tty/serial/jsm/Makefile`
- Purpose: Kbuild entry for the Digi/Jasmine multiport serial driver.
- Important symbols/config: `obj-$(CONFIG_SERIAL_JSM) += jsm.o`; composite object list `jsm-objs := jsm_driver.o jsm_neo.o jsm_tty.o jsm_cls.o`.
- Dependencies: Kconfig symbol `CONFIG_SERIAL_JSM` and the four object files listed here.
- Integration role: expresses that the driver is a single module/built-in made from common probe/core logic plus hardware-specific Neo and Classic backends and tty glue.
- Risks: none in logic; the main study value is confirming source composition and that `jsm_tty.o` is required even though it is not present in this prompt.
- Study notes: use this to separate responsibilities: `jsm_driver.c` is PCI/core, `jsm_cls.c` and `jsm_neo.c` are board backends, `jsm_tty.c` likely binds them to serial-core.

## `sources/bpf-next/drivers/tty/serial/jsm/jsm.h`
- Purpose: shared internal header for Digi JSM Classic/Neo drivers.
- Important symbols/config: debug mask enum and `jsm_dbg()`, board/channel limits (`MAXPORTS`, queue sizes), PCI IDs, board type/state constants, backend vtable `struct board_ops`, state structs `struct jsm_board` and `struct jsm_channel`, Classic and Neo UART register layouts, and many Exar-specific FIFO/flow-control constants.
- Dependencies: kernel/tty/serial-core types plus backend files that fill `board_ops`. Hardware register structs here are directly consumed by `jsm_cls.c` and `jsm_neo.c`.
- Integration role: centralizes the driver’s internal ABI: board discovery fills `jsm_board`, tty/port glue uses `jsm_channel`, and backend implementations are selected via `bd_ops`.
- Risks: this header exposes a lot of mutable shared state and flag bits; concurrency depends on callers respecting `ch_lock`, `bd_intr_lock`, and serial-core locking. The mixed use of `u64` for MMIO base addresses and counters reflects both hardware mapping and large lifetime stats.
- Study notes: understand `board_ops` first; it defines the exact seam between common code and Classic/Neo-specific UART behavior.

## `sources/bpf-next/drivers/tty/serial/jsm/jsm_cls.c`
- Purpose: Classic-board backend for JSM, targeting Exar 654-style UARTs on Digi Classic adapters.
- Important symbols/config: baud table, flow-control programming helpers (`cls_set_*_flow_control`), RX/TX FIFO movement helpers, ISR parser `cls_parse_isr()`, modem parsing, line programming in `cls_param()`, and exported `jsm_cls_ops`.
- Dependencies: `jsm.h`, UART register definitions from `serial_reg.h`, PCI/MMIO byte accessors, tty/serial-core state via `jsm_channel->uart_port`. This file relies on common code to allocate channels, queues, and call backend hooks.
- Integration role: implements the `board_ops` contract for Classic hardware: interrupt service, UART init/off, termios-ish parameter application, modem signal assertion, FIFO flushes, break handling, and queue-to-UART copying.
- Risks: enhanced-register access requires temporarily setting `LCR=0xBF`; mistakes here can program the wrong register bank. RX queue overflow is handled by dropping oldest data intentionally. `cls_parse_modem()` appears to call `uart_handle_dcd_change()` for `UART_MSR_DDSR`/CTS changes, which is suspicious. Interrupt decoding uses `if (isr & mask)` on IIR values that are usually encoded fields, so semantics deserve careful validation.
- Study notes: this backend implements software queues in front of UART FIFOs; read `cls_copy_data_from_uart_to_queue()` and `cls_copy_data_from_queue_to_uart()` before looking at interrupts.

## `sources/bpf-next/drivers/tty/serial/jsm/jsm_driver.c`
- Purpose: common PCI probe/remove and error-recovery layer for Digi JSM boards, plus `uart_driver` registration.
- Important symbols/config: `jsm_uart_driver`, PCI ID table `jsm_pci_tbl`, `jsm_probe_one()`, `jsm_remove_one()`, AER callbacks, module param `jsm_debug`, and board classification logic that chooses Classic vs Neo backend and BAR layout.
- Dependencies: PCI core/AER, serial-core, shared structs in `jsm.h`, and common helpers `jsm_tty_init()`, `jsm_uart_port_init()`, `jsm_remove_uart_port()` defined elsewhere.
- Integration role: maps PCI resources, selects `bd_ops`, sets UART offset/dividend, requests shared IRQ through the backend ISR, initializes tty/uart-port objects, and hooks the board into PCI driver lifetime.
- Risks: explicit comment notes a leak path if `jsm_uart_port_init()` fails after `jsm_tty_init()`. Device-ID switches reference names not defined in the visible header snippet, so this file clearly depends on more shared definitions outside the prompt. Resource setup differs sharply between Classic and Neo, including legacy `outb()` interrupt enable on Classic.
- Study notes: this file is the control-plane entry; pair it with `jsm.h` to see how board-level state is prepared before backend UART logic starts.

## `sources/bpf-next/drivers/tty/serial/jsm/jsm_neo.c`
- Purpose: Neo-board backend for JSM, targeting Exar XR17C15x-style UARTs with larger FIFOs and extended interrupt/status handling.
- Important symbols/config: `neo_pci_posting_flush()`, flow-control helpers (`neo_set_*_flow_control`), burst RX/TX FIFO movers, interrupt decoders `neo_parse_isr()` and `neo_parse_lsr()`, line programming in `neo_param()`, top-level ISR `neo_intr()`, and exported `jsm_neo_ops`.
- Dependencies: `jsm.h`, serial/UART constants, MMIO byte and block I/O (`memcpy_fromio`, `memcpy_toio`), tty state, and common channel setup from the unseen shared code.
- Integration role: fulfills `board_ops` for Neo hardware. Compared with Classic, it uses wider FIFOs, a 32-bit board interrupt summary register, special handling for Exar FIFO count quirks, and explicit PCI posting flushes after control writes.
- Risks: several hardware-workaround paths are called out explicitly: bogus RX FIFO counts, occasional wrong interrupt type reports, and the need to zero `EFR` before reprogramming. RX buffering mixes bulk FIFO reads with bytewise cleanup on error, so queue accounting correctness matters. Like the Classic backend, modem-change handling should be reviewed carefully for correct CTS/DCD callbacks.
- Study notes: the key Neo-specific concepts are the 32-bit global interrupt word and burst FIFO accessors. Start with `neo_intr()` to see how board-level interrupt routing feeds into per-channel RX/TX/modem handlers.

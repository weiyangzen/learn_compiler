## `sources/bpf-next/drivers/tty/ipwireless/main.c`
- Purpose: PCMCIA-facing entrypoint for the IPWireless 3G driver. It matches supported cards, claims I/O and memory windows, creates the hardware/network/TTY sublayers, and tears everything down on removal.
- Important symbols/configuration: `ipw_ids` is the PCMCIA ID table; module params `ipwireless_debug`, `ipwireless_loopback`, and `ipwireless_out_queue` control verbosity, raw RAS exposure, and PPP TX queue depth. `signalled_reboot_work()` and `signalled_reboot_callback()` convert a hardware reboot signal into process-context `pcmcia_reset_card()`.
- Dependencies: heavy PCMCIA API use (`pcmcia_request_io`, `pcmcia_request_window`, `pcmcia_map_mem_page`, `pcmcia_request_irq`, `pcmcia_enable_device`), MMIO mapping via `ioremap`, and internal subsystems from `hardware.h`, `network.h`, and `tty.h`.
- Integration role: `config_ipwireless()` is the orchestration point. It probes resources, initializes hardware v1 state, installs the interrupt handler, creates `ipwireless_network` and `ipwireless_tty`, then runs `ipwireless_init_hardware_v2_v3()` before enabling the device so interrupts only arrive after software is ready.
- Risks: cleanup paths are manual and multi-stage; error unwinding is easy to break. `config_ipwireless()` returns `-1` on failure instead of propagating specific error codes. Lifetime depends on `ipwireless_detach()` always tolerating partial initialization.
- Study notes: follow resource ownership across `ipwireless_probe()`, `config_ipwireless()`, `release_ipwireless()`, and `ipwireless_detach()`; this file is the top-level lifecycle map for the driver.

## `sources/bpf-next/drivers/tty/ipwireless/main.h`
- Purpose: shared driver-level definitions for the IPWireless PCMCIA stack.
- Important symbols/configuration: branding/version macros, queue size constants `IPWIRELESS_TX_QUEUE_SIZE` and `IPWIRELESS_RX_QUEUE_SIZE`, and `struct ipw_dev`, which binds together PCMCIA state, mapped memory, hardware context, network context, TTY context, and reboot work item.
- Dependencies: pulls in PCMCIA types and `hardware.h`; forward-declares `ipw_network` and `ipw_tty`.
- Integration role: this is the cross-file state carrier used by `main.c` and indirectly by sublayers needing global module params.
- Risks: queue-size constants are globally visible policy knobs; changes affect TTY/network buffering assumptions elsewhere. `IPWIRELESS_STATE_DEBUG` is enabled unconditionally in the header, so compile-time debug behavior may be broader than expected.
- Study notes: `struct ipw_dev` is the anchor object to keep in mind while reading the rest of the IPWireless sources.

## `sources/bpf-next/drivers/tty/ipwireless/network.c`
- Purpose: PPP/network adaptation layer for the IPWireless card. It connects hardware packet/control events to Linux PPP and to associated TTYs.
- Important symbols/configuration: `struct ipw_network` tracks the hardware pointer, active `ppp_channel`, per-channel associated TTYs, PPP flow-control state, ioctl state (`flags`, `rbits`, `xaccm`, `raccm`, `mru`), and online/offline work items. `MAX_ASSOCIATED_TTYS` limits fanout per channel.
- Dependencies: Linux PPP core (`ppp_channel`, `ppp_register_channel`, `ppp_input`, `ppp_output_wakeup`), skb allocation, workqueues, spinlocks/mutexes, and internal hardware/TTY hooks.
- Integration role: outbound PPP frames go through `ipwireless_ppp_start_xmit()` into `ipwireless_send_packet()` on `IPW_CHANNEL_RAS`; inbound hardware packets are either delivered to PPP when the modem tty is online and DCD is asserted, or copied to attached TTYs. `do_go_online()`/`do_go_offline()` lazily register and unregister PPP channels in workqueue context.
- Risks: concurrency is non-trivial. `ppp_channel` is protected by both `lock` and `close_lock`; packet TX completion mutates queue counters asynchronously. `ipwireless_ppp_start_xmit()` increments `outgoing_packets_queued` before send and returns `0` on send failure without visibly compensating that counter, so queue accounting deserves scrutiny. PPP ioctl handling is largely compatibility scaffolding and comments admit it is “not actually used”.
- Study notes: the key behavioral split is “RAS as PPP when modem online” vs “RAS as plain tty data otherwise”. Track `ras_control_lines`, `ipwireless_tty_is_modem()`, and `IPW_CONTROL_LINE_DCD`.

## `sources/bpf-next/drivers/tty/ipwireless/network.h`
- Purpose: public interface for the IPWireless network/PPP layer.
- Important symbols/configuration: channel IDs `IPW_CHANNEL_RAS`, `IPW_CHANNEL_DIALLER`, `IPW_CHANNEL_CONSOLE`, and `NO_OF_IPW_CHANNELS`. Public APIs cover hardware event ingress, TTY association, PPP open/close, and PPP channel metadata queries.
- Dependencies: only basic types plus forward declarations for `ipw_network`, `ipw_tty`, and `ipw_hardware`.
- Integration role: this header defines the contract used by the hardware layer to push control/data upward and by the TTY layer to trigger PPP state transitions.
- Risks: channel numbering is ABI-like within this driver family; mismatches with hardware protocol or TTY assumptions would misroute data.
- Study notes: use this header as the minimal map of which services the network layer exposes to the rest of the driver.

## `sources/bpf-next/drivers/tty/ipwireless/setup_protocol.h`
- Purpose: wire-format definition for the device setup/configuration protocol.
- Important symbols/configuration: setup protocol version `TL_SETUP_VERSION`, timeout/retry constants, signal numbers for version query/config/open/close/info/reboot messages, driver type constants (`COMM_DRIVER`, `NDISWAN_DRIVER`), and packed message structs/unions.
- Dependencies: no external code beyond standard C layout; uses `__attribute__((__packed__))` everywhere to pin on-wire layout.
- Integration role: this is the ABI description shared with firmware/hardware setup handling elsewhere in the IPWireless stack.
- Risks: signal numbers 0-9 are explicitly reserved and “must not be reused”; structure packing and exact byte fields are critical for compatibility. Naming is inconsistent (`tl_setup_info_msgAck`, `TlSetupRebootMsgAck`, `InfoMsg` union field), so readers should not expect uniform style.
- Study notes: treat this file as protocol documentation. The receive-side union `ipw_setup_rx_msg` is the fastest way to enumerate messages the driver expects back from the card.

## `sources/bpf-next/drivers/tty/ipwireless/tty.c`
- Purpose: TTY frontend for IPWireless channels. It registers `ttyIPWp*` devices, bridges open/close/write/ioctl semantics to hardware and PPP, and forwards inbound data into the tty flip buffer.
- Important symbols/configuration: three tty types (`TTYTYPE_MODEM`, `TTYTYPE_MONITOR`, `TTYTYPE_RAS_RAW`), minor layout constants, global `ttys[]`, and per-port `struct ipw_tty` with `tty_port`, channel mapping, control-line shadow state, mutex, and queued TX byte count.
- Dependencies: Linux tty core (`tty_port`, `tty_driver`, flip buffer helpers, `tty_vhangup`, `tty_hangup`), PPP ioctl numbers, internal network/hardware APIs, and module param `ipwireless_loopback`.
- Integration role: `ipwireless_tty_create()` allocates a trio of devices per free slot range and associates them with network channels. Opening a modem tty triggers `ipwireless_ppp_open()`, closing the last modem user triggers `ipwireless_ppp_close()`. `ipwireless_tty_notify_control_line_change()` propagates DCD loss into a hangup so userspace PPP can detect link drop.
- Risks: several comments explicitly call out locking uncertainty around ioctl/hangup/write-room paths. `ipw_write()` always sends on `IPW_CHANNEL_RAS` rather than `tty->channel_idx`, which is deliberate for the exposed raw/modem model but easy to misread. Partial creation failure in `ipwireless_tty_create()` can leak already-added TTYs unless callers clean up via the higher-level object destroy path.
- Study notes: understand the minor-number scheme first: each base slot yields modem, monitor, and optionally raw-RAS devices separated by `IPWIRELESS_PCMCIA_MINOR_RANGE`.

## `sources/bpf-next/drivers/tty/ipwireless/tty.h`
- Purpose: public TTY-layer declarations for the IPWireless driver.
- Important symbols/configuration: lifecycle APIs (`ipwireless_tty_init`, `ipwireless_tty_release`, `ipwireless_tty_create`, `ipwireless_tty_free`) plus ingress helpers for received data and control-line changes.
- Dependencies: forward declarations only, with PCMCIA headers included for shared type environment.
- Integration role: this header is consumed by driver init/teardown and by the network layer when delivering data/control notifications to tty instances.
- Risks: interface is intentionally narrow; callers must honor the documented ordering note from `tty.c` that `ipwireless_tty_free()` must run before network destruction.
- Study notes: the small API surface helps separate tty concerns from the rest of the driver, even though actual lifetime coupling remains tight.

## `sources/bpf-next/drivers/tty/mips_ejtag_fdc.c`
- Purpose: built-in TTY/console/KGDB driver for MIPS EJTAG Fast Debug Channels. It exposes 16 per-CPU tty channels, supports a console and early console, and optionally uses the same transport for KGDB.
- Important symbols/configuration: register offsets/bitfields for FDC CSRs; `NUM_TTY_CHANNELS`; polling fallback interval `FDC_TTY_POLL`; `struct mips_ejtag_fdc_tty` for device-global state and `struct mips_ejtag_fdc_tty_port` for per-channel buffers/locks. The custom `fdc_word` encoding compacts 1-4 bytes into a single FDC word via `mips_ejtag_fdc_encode()` / `decode()`.
- Dependencies: MIPS CDMM discovery (`mips_cdmm_early_probe`, `builtin_mips_cdmm_driver`), tty core, console core, kthreads, timers, raw/spin locks, optional `CONFIG_MAGIC_SYSRQ`, `CONFIG_MIPS_EJTAG_FDC_EARLYCON`, and `CONFIG_MIPS_EJTAG_FDC_KGDB`.
- Integration role: probe allocates the tty driver, maps registers, sizes per-port xmit buffers from hardware FIFO depth, starts a CPU-pinned writer kthread, and either installs IRQ-driven RX/TX handling or starts a pinned polling timer. Console write paths bypass tty buffering and write directly to per-CPU FDC registers.
- Risks: strongly CPU-affine design means correctness depends on keeping console, timer, and writer thread on the expected CPU. The encoder loop is subtle and worth auditing carefully. Shutdown ordering is important: RX buffers are nulled under raw lock because timer/IRQ may still race. `wait_for_completion(&xmit_empty)` in port shutdown can block on TX progress.
- Study notes: the file has three layered interfaces over one transport: normal tty, console/earlycon, and KGDB. Read them separately after understanding the FDC word format and the common event handler `mips_ejtag_fdc_handle()`.

## `sources/bpf-next/drivers/tty/moxa.c`
- Purpose: MOXA Intellio multiport serial driver for board families that boot onboard firmware into shared memory and then expose tty ports backed by dual-ported RAM and firmware commands.
- Important symbols/configuration: large block of firmware/board constants for C218/C320/CP204J memory maps, firmware function codes, interrupt/status flags, queue geometry, and per-board/port structures. Driver-wide globals include `moxa_boards[]`, `moxaDriver`, `moxaTimer`, `moxa_lock`, and module parameter `ttymajor`.
- Dependencies: PCI, firmware loader (`request_firmware`), tty core, timer-based polling instead of a normal IRQ handler, MMIO via `ioremap`, and lots of low-level shared-memory register access.
- Integration role: probe maps BAR 2, identifies a free board slot, loads BIOS/firmware blobs, initializes per-port DRAM tables, registers tty devices, and starts a periodic timer that polls firmware interrupt tables and services RX/TX state. Port ops are mostly wrappers around firmware commands like `FC_EnableCH`, `FC_SetDataMode`, `FC_SetBaud`, `FC_SetFlowCtl`, and shared-memory ring-buffer accessors.
- Risks: firmware format and memory layout are effectively ABI. The loader code has many timing-dependent waits and retries. Polling-based servicing plus shared-memory rings increases risk of racey teardown or stale port state. Port lifetime is unusual: `moxa_board_deinit()` waits in a loop for ports to become uninitialized after hangup. There is a visible indentation anomaly in `moxa_shutdown()` that is harmless semantically but worth noting in review context.
- Study notes: this file mixes three concerns in one translation unit: firmware loading/board bring-up, tty frontend, and port/firmware command helpers. Start from `moxa_init_board()` and `moxa_poll()` to understand the control flow before diving into the many `MoxaPort*` helpers.

## `sources/bpf-next/drivers/tty/mxser.c`
- Purpose: MOXA Smartio/Industio multiport serial driver for PCI UART-based boards, including support for MOXA “MUST” enhanced UART variants and RS-232/422/485 mode control.
- Important symbols/configuration: PCI ID table encodes port counts and `MXSER_HIGHBAUD`; `struct mxser_board` owns IRQ/vector/MUST identity and flexible array of `mxser_port`; `struct mxser_port` stores UART register shadow state, FIFO thresholds, modem counters, and tty port state. Numerous `MOXA_MUST_*` definitions describe enhanced-bank registers and interrupt semantics.
- Dependencies: PCI, tty core, legacy UART register programming (`inb`/`outb` against `serial_reg.h` offsets), shared IRQ handling, kfifo-backed transmit buffers, and optional vendor-specific op-mode ioctl path.
- Integration role: `mxser_probe()` allocates a board, requests I/O regions, initializes each UART, requests the shared IRQ, and registers tty devices. `mxser_activate()` programs the UART on open. Runtime flow is classic interrupt-driven serial: RX via `mxser_receive_chars*()`, TX via `mxser_transmit_chars()`, modem-status via `mxser_check_modem_status()`, and configuration through `mxser_change_speed()` plus serial ioctls.
- Risks: enhanced MUST bank switching is stateful and easy to misuse; helpers carefully save/restore LCR/EFR context. Interrupt handling loops with `MXSER_ISR_PASS_LIMIT` to avoid livelock, but repeated IRQ storms are still a concern. `mxser_tx_empty()` returns the negation of `UART_LSR_TEMT` despite its name, so callers must be read carefully; `mxser_wait_until_sent()` compensates by looping while that helper reports busy.
- Study notes: separate the generic UART path from the MUST-specific extensions. The main architectural split is “standard 16550-like serial driver” plus a vendor banked-register layer that adds larger FIFOs, software-flow-control offload, and per-port op-mode control.

## `sources/bpf-next/drivers/tty/hvc/hvc_console.c`
- Purpose: core HVC tty/console driver that bridges Linux `console`/`tty` APIs to backend-specific `hv_ops` implementations.
- Important symbols/configuration: `struct console hvc_console`, global `hvc_driver`, `hvc_task`, `hvc_structs` list, early-console tables `cons_ops[]`/`vtermnos[]`, polling thread `khvcd`, buffer sizes `N_OUTBUF`/`N_INBUF`, backoff `timeout` with `MIN_TIMEOUT`/`MAX_TIMEOUT`.
- Dependencies: relies on `struct hvc_struct`/`struct hv_ops` from `hvc_console.h`, tty core (`tty_port_*`, flip buffer, hangup, modem control), and backend `get_chars`/`put_chars`/`flush`/notifier hooks.
- Integration role: `hvc_instantiate()` registers early console slots, `hvc_alloc()` attaches hotplug/runtime backends, `__hvc_poll()` multiplexes backend I/O, and tty ops expose open/close/write/throttle/modem-control behavior to userspace.
- Risks and study notes: concurrency is central (`hvc_structs_mutex`, `hp->lock`, port lock, workqueue resize); `hvc_write()` contains an explicit `FIXME` around an unprotected `port.count` check; lazy init via `hvc_needs_init` is one-shot and appears non-retrying on failure; hangup/close/remove paths depend on correct `tty_port` refcounting and notifier semantics.

## `sources/bpf-next/drivers/tty/hvc/hvc_console.h`
- Purpose: shared HVC core/backend contract.
- Important symbols/configuration: `MAX_NR_HVC_CONSOLES` limits early-console slots to 16; `HVC_ALLOC_TTY_ADAPTERS` reserves 8 tty adapters for the generic driver; `struct hvc_struct` embeds `tty_port`, output buffer state, resize work, backend pointer, and list links.
- Dependencies: imports tty/spinlock types; `struct hv_ops` defines the backend ABI (`get_chars`, `put_chars`, `flush`, notifier hooks, modem-control hooks, `dtr_rts`).
- Integration role: exposes `hvc_instantiate()`, `hvc_alloc()`, `hvc_remove()`, `hvc_poll()`, `hvc_kick()`, and resize helpers used by every backend in this subset.
- Risks and study notes: backend authors must obey locking comments, especially around `__hvc_resize()` and notifier callbacks; console-slot count and tty-allocation count are compile-time limits; `cpus_are_in_xmon()` is stubbed out unless `CONFIG_XMON && CONFIG_SMP`.

## `sources/bpf-next/drivers/tty/hvc/hvc_dcc.c`
- Purpose: HVC backend for ARM DCC debug console, including earlycon support.
- Important symbols/configuration: DCC status bits `DCC_STATUS_RX`/`DCC_STATUS_TX`, FIFO sizes `DCC_INBUF_SIZE`/`DCC_OUTBUF_SIZE`, optional SMP serialization path behind `CONFIG_HVC_DCC_SERIALIZE_SMP`, work items `dcc_pwork` and `dcc_gwork`.
- Dependencies: uses low-level `__dcc_*` accessors, `kfifo`, workqueues, CPU topology helpers, and HVC core entry points `hvc_instantiate()`/`hvc_alloc()`.
- Integration role: registers early boot console via `EARLYCON_DECLARE`, exposes `hvc_dcc_get_put_ops`, instantiates console slot 0, and allocates an HVC tty device at `device_initcall` time if DCC is usable.
- Risks and study notes: SMP mode deliberately funnels traffic through CPU0 and disables CPU hotplug; read/write can degrade to FIFO buffering and scheduled work instead of direct DCC access; `hvc_dcc_check()` is heuristic and time-based.

## `sources/bpf-next/drivers/tty/hvc/hvc_irq.c`
- Purpose: shared IRQ-based notifier glue for HVC backends.
- Important symbols/configuration: `hvc_handle_interrupt()`, `notifier_add_irq()`, `notifier_del_irq()`, `notifier_hangup_irq()`.
- Dependencies: backend passes IRQ number in `hvc_alloc(..., data, ...)`; generic code calls `hvc_poll()` and `hvc_kick()` from interrupt context.
- Integration role: provides the default `hv_ops` notifier callbacks used by multiple backends (`opal` raw mode, `vio` raw mode, Xen, etc.).
- Risks and study notes: handler always returns `IRQ_HANDLED`; correctness depends on shared-thread polling rather than per-device interrupt work; `hp->flags` flows directly into `request_irq()`.

## `sources/bpf-next/drivers/tty/hvc/hvc_iucv.c`
- Purpose: z/VM IUCV-backed HVC implementation with multi-line tty devices, connection filtering, sysfs state, and message-based transport.
- Important symbols/configuration: message types `MSG_TYPE_*`, states `IUCV_DISCONN`/`CONNECTED`/`SEVERED` and `TTY_CLOSED`/`OPENED`, `struct hvc_iucv_private`, mempool-backed `struct iucv_tty_buffer`, filter limits `MAX_VMID_FILTER`, module parameter plumbing for `hvc_iucv_allow`.
- Dependencies: IUCV subsystem (`iucv_register`, path/message callbacks, device allocation), EBCDIC helpers, workqueues, wait queues, HVC core resize/hangup/notifier hooks.
- Integration role: registers console slot 0 early with `hvc_instantiate()`, allocates per-line HVC devices with `hvc_alloc()`, maps IUCV message traffic into HVC `get_chars`/`put_chars`, and exposes per-device `termid`/`state`/`peer` attributes.
- Risks and study notes: lock ordering is subtle (`priv->lock` vs IUCV/path operations); sever/hangup is intentionally two-phase and special-cases console sessions; message receive is lazy and can return `-EPIPE` to force tty hangup; filter parsing may be deferred until slab is available.

## `sources/bpf-next/drivers/tty/hvc/hvc_opal.c`
- Purpose: PowerNV/OPAL HVC backend supporting raw console mode and HVSI protocol mode.
- Important symbols/configuration: DT match table `hvc_opal_match`, `hv_protocol_t`, per-console `struct hvc_opal_priv`, `hvc_opal_raw_ops` vs `hvc_opal_hvsi_ops`, early boot globals `hvc_opal_boot_priv`/`hvc_opal_boot_termno`.
- Dependencies: OPAL firmware calls (`opal_get_chars`, `opal_put_chars`, `opal_flush_chars`, `opal_event_request`), device tree, platform bus, and reusable HVSI helpers from `hvsi_lib`.
- Integration role: early init wires `udbg_*` and preferred console selection; runtime probe allocates backend state, maps terminal number from DT `reg`, requests IRQ/event source, and creates HVC tty instances.
- Risks and study notes: boot-console state is shared with runtime probe via `hvc_opal_boot_priv`; HVSI path layers IRQ notifier setup with protocol open/close; duplicate terminal numbers are rejected; IRQ sharing is explicitly enabled with `IRQF_SHARED`.

## `sources/bpf-next/drivers/tty/hvc/hvc_riscv_sbi.c`
- Purpose: minimal RISC-V SBI HVC backend.
- Important symbols/configuration: two backend op tables, `hvc_sbi_v01_ops` for legacy SBI console and `hvc_sbi_dbcn_ops` for debug console extension.
- Dependencies: `sbi_console_putchar/getchar`, `sbi_debug_console_write/read`, `sbi_debug_console_available`, and HVC core allocation/instantiation.
- Integration role: picks the debug-console extension when present, otherwise falls back to SBI v0.1 if enabled, always on slot/vterm 0.
- Risks and study notes: single-device design only; no IRQ/notifier/flush support; behavior depends entirely on firmware polling primitives.

## `sources/bpf-next/drivers/tty/hvc/hvc_rtas.c`
- Purpose: RTAS-backed HVC implementation for Power systems.
- Important symbols/configuration: singleton cookie `hvc_rtas_cookie`, cached RTAS tokens `rtascons_put_char_token`/`rtascons_get_char_token`, static device pointer `hvc_rtas_dev`.
- Dependencies: RTAS token lookup and `rtas_call()`, plus HVC core instantiate/alloc APIs.
- Integration role: `console_initcall` makes `hvc0` the preferred early console; `device_initcall` later allocates the tty-capable HVC device.
- Risks and study notes: hard dependency on both RTAS services being present; singleton enforcement via `BUG_ON(hvc_rtas_dev)`; pure polling backend with no notifier/flow-control hooks.

## `sources/bpf-next/drivers/tty/hvc/hvc_udbg.c`
- Purpose: HVC backend over PowerPC `udbg` debug I/O hooks.
- Important symbols/configuration: `hvc_udbg_ops`, singleton `hvc_udbg_dev`.
- Dependencies: external `udbg_putc`/`udbg_getc_poll`, HVC core instantiate/alloc, console-preference setup.
- Integration role: exposes a simple fallback console/tty path when `udbg_putc` exists; console is instantiated at boot and tty is allocated at device-init time.
- Risks and study notes: read support disappears if `udbg_getc_poll` is absent; singleton backend only; no backend-specific flush or interrupt support.

## `sources/bpf-next/drivers/tty/hvc/hvc_vio.c`
- Purpose: pSeries VIO-backed HVC implementation for `hvterm1` raw consoles and `hvterm-protocol` HVSI consoles.
- Important symbols/configuration: VIO ID table, `struct hvterm_priv`, `hvterm_privs[]`, protocol split `hvterm_raw_ops`/`hvterm_hvsi_ops`, early boot `hvterm_priv0`.
- Dependencies: VIO bus, hypervisor console calls `hvc_get_chars`/`hvc_put_chars`, `hvsilib_*` for HVSI, OF stdout detection, `udbg_*` hooks.
- Integration role: early init binds the boot console from `/chosen/stdout`; runtime VIO probe allocates or reuses per-slot backend state, then creates an HVC tty via `hvc_alloc()`.
- Risks and study notes: HVC `vtermno` here is a logical slot index, while `hvterm_priv.termno` carries the real firmware unit address; raw receive path strips a known hypervisor `\r\0` quirk; slot count is capped by `MAX_NR_HVC_CONSOLES`; old-HVSI compatibility can suppress full HVC registration.

## `sources/bpf-next/drivers/tty/hvc/hvc_xen.c`
- Purpose: Xen HVC backend for dom0 console I/O, domU ring/event-channel consoles, and optional Xenbus frontend console devices.
- Important symbols/configuration: `struct xencons_info`, global `xenconsoles` list, `HVC_COOKIE`, `domU_hvc_ops` vs `dom0_hvc_ops`, frontend-only Xenbus driver under `CONFIG_HVC_XEN_FRONTEND`.
- Dependencies: Xen hypercalls, shared console ring ABI, event channels, grant tables, Xenbus state machine, HVC core, and optional early console plumbing.
- Integration role: initializes the primary console differently for initial domains, PV guests, and HVM guests; allocates HVC devices around either `CONSOLEIO` or shared rings; can also expose extra frontend consoles from Xenbus `console` devices.
- Risks and study notes: teardown/resume paths are complex because evtchn/grant refs/HVC lifetime must stay synchronized; ring index validity is checked defensively and can hard-fail I/O; domU writes deliberately poll/yield until all bytes are sent.

## `sources/bpf-next/drivers/tty/hvc/hvcs.c`
- Purpose: separate tty driver for IBM Hypervisor Virtual Console Server adapters, not just local HVC consoles; it connects a server-side virtual terminal to partner guest consoles.
- Important symbols/configuration: module version `1.3.3`, default/max device counts, `struct hvcs_struct`, global `hvcs_task`, index allocator `hvcs_index_list`, sysfs attributes for partner state and driver-wide `rescan`.
- Dependencies: VIO bus, hypervisor server APIs (`hvcs_get_partner_info`, `hvcs_register_connection`, `hvcs_free_connection`), tty core, interrupt handling, and a shared page buffer for partner-info queries.
- Integration role: probes `serial-server/hvterm2` devices, lazily initializes the tty driver on first use, exposes `/dev/hvcs*`, and uses `khvcsd` plus IRQ callbacks to shuttle data and connection state.
- Risks and study notes: heavy manual lifecycle management (`port.count`, `port.tty`, `destroyed` completion, IRQ enable/disable) makes hotplug/open/close races the main study area; partner selection is firmware-driven and can require explicit sysfs rescans; driver capacity is fixed at init from module parameter/default.

## `sources/bpf-next/drivers/tty/hvc/hvsi.c`
- Purpose: older dedicated HVSI tty/console driver implementing the full Host Virtual Serial Interface state machine itself.
- Important symbols/configuration: fixed `MAX_NR_HVSI_CONSOLES` 4, protocol states `HVSI_CLOSED` through `HVSI_FSP_DIED`, `struct hvsi_struct`, delayed writer work, handshake work, packet parser helpers, console flag `HVSI_CONSOLE`.
- Dependencies: pSeries hypervisor console calls, OF discovery of `hvterm-protocol`, tty/console core, IRQs, sysrq support, HVSI packet ABI from `asm/hvsi.h`.
- Integration role: scans device tree at `console_initcall`, optionally registers a boot console immediately, later allocates a tty driver and IRQs at `device_initcall`, and keeps protocol handshaking/modem control inside this file.
- Risks and study notes: protocol handling is timeout-based and packet-driven, with explicit re-handshake on FSP restarts; throttle handling uses a side buffer because packet payloads can exceed tty throttling thresholds; output flushing depends on delayed work and can drop buffered data on timeout/close.

## `sources/bpf-next/drivers/tty/hvc/hvsi_lib.c`
- Purpose: reusable HVSI protocol library used by newer HVC backends (`hvc_opal`, `hvc_vio`) instead of duplicating `hvsi.c`.
- Important symbols/configuration: `hvsi_send_packet()`, handshake helpers `hvsi_start_handshake()`/`hvsilib_establish()`, modem-control helpers `hvsilib_read_mctrl()`/`hvsilib_write_mctrl()`, parser state in `hvsi_priv`.
- Dependencies: caller-supplied `get_chars`/`put_chars`, `hvsi_priv` definition from `asm/hvsi.h`, HVC lock discipline in callers, and HVC hangup semantics (`-EPIPE` on lost establishment).
- Integration role: abstracts packet parsing, establishment, close, DTR/CD handling, and tty association so backend files only supply transport and notifier wiring.
- Risks and study notes: `hvsi_send_packet()` explicitly assumes transport writes succeed in practice; establishment/read-mctrl are polling loops with millisecond sleeps; carrier loss on non-console sessions triggers protocol close rather than passive state update.

## `sources/bpf-next/drivers/tty/ipwireless/Makefile`
- Purpose: build manifest for the IPWireless tty/network driver.
- Important symbols/configuration: `obj-$(CONFIG_IPWIRELESS) += ipwireless.o` and component list `hardware.o main.o network.o tty.o`.
- Dependencies: build is gated entirely by `CONFIG_IPWIRELESS`.
- Integration role: shows `hardware.c` is one layer in a larger combined driver object.
- Risks and study notes: none in logic; useful as the entry point for identifying compilation unit boundaries.

## `sources/bpf-next/drivers/tty/ipwireless/hardware.c`
- Purpose: low-level transport/interrupt engine for the IPWireless 3G PCMCIA card, handling framing, hardware-version differences, setup protocol, RX/TX scheduling, and control-line signaling.
- Important symbols/configuration: `struct ipw_hardware`, `struct ipw_tx_packet`, `struct ipw_rx_packet`, link-layer MTUs `LL_MTU_V1`/`LL_MTU_V2`, priority queues `PRIO_SETUP`/`CTRL`/`DATA`, hardware register maps for V1 and V2/V3, setup-state timer `setup_timer`.
- Dependencies: interacts with `setup_protocol.h` message types, `network.h` callbacks, `main.h` state, IRQ/tasklet/workqueue/timer infrastructure, and I/O port / memory-mapped register accessors.
- Integration role: exports creation/init/free routines, IRQ handler, packet send path, DTR/RTS control, and network association; tasklet handles fast TX/RX hardware servicing while workqueue `ipw_receive_data_work` hands completed packets to upper layers in sleepable context.
- Risks and study notes: concurrency is split across spinlocks, tasklet, workqueue, and timer; receive assembly and RX pool reuse are performance-sensitive and easy to race conceptually; V2/V3 startup and interrupt handling have multiple fallbacks (`memreg_tx_new` vs `old`, serial-number detection, reboot/setup message handling); backpressure only blocks DATA processing via `rx_bytes_queued`.

## `sources/bpf-next/drivers/tty/ipwireless/hardware.h`
- Purpose: public hardware-layer API for the IPWireless driver.
- Important symbols/configuration: control-line bitmask definitions `IPW_CONTROL_LINE_*`; opaque `struct ipw_hardware`; exported lifecycle, init, IRQ, packet-send, modem-control, and network-association functions.
- Dependencies: upper layers depend on this header for the hardware abstraction; implementation expectations include IRQ-context safety for `ipwireless_interrupt()` and lifecycle ordering around `ipwireless_stop_interrupts()`.
- Integration role: defines the contract between `hardware.c` and the rest of the combined driver object listed in the Makefile.
- Risks and study notes: API is small but stateful; callers must respect version-specific init flow (`init_hardware_v1` vs `init_hardware_v2_v3`) and stop/free ordering that is only documented in the implementation.

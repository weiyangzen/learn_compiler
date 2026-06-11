## `sources/bpf-next/drivers/input/serio/hil_mlc.c`
Purpose: generic HP-HIL MLC core that owns device discovery, loop management, polling, and the serio-facing abstraction used by a lower transport driver.  
Important symbols/configuration: global `hil_mlcs` list plus `hil_mlcs_tasklet` and `hil_mlcs_kicker`; exported `hil_mlc_register()` / `hil_mlc_unregister()`; discovery helpers around `di_map`, `di_scratch`, `serio_map`; large table-driven state machine `hil_mlc_se[]` with nodes like `HILSEN_DISC`, `HILSEN_MATCH`, `HILSEN_OPERATE`, `HILSEN_DSR`.  
Dependencies/integration: depends on `linux/hil_mlc.h` types and on transport callbacks in each `hil_mlc` (`in`, `out`, `cts`); registers per-device `struct serio` ports and feeds upper serio drivers via `drv->interrupt()` and `serio_rescan()`.  
Risks/study notes: concurrency is split across rwlocks, semaphores, tasklet, and timer; packet assembly logic assumes sub-driver ISR correctly releases `isem`; many `BUG_ON()`s make malformed state fatal; the state table is the main study surface because control flow is encoded indirectly through `HILSEN_*` return conventions.

## `sources/bpf-next/drivers/input/serio/hp_sdc.c`
Purpose: low-level HP System Device Controller driver implementing queued transactions, IRQ demux, and shared access to timer/HIL/cooked interrupt streams.  
Important symbols/configuration: singleton `hp_sdc`; exported IRQ hook registration/release APIs and transaction queue APIs; core engine is `hp_sdc_put()` plus `hp_sdc_tasklet()`; ISR routes by `HP_SDC_STATUS_IRQMASK`; `no_hpsdc` module param disables the driver.  
Dependencies/integration: serves as the hardware backend for `hp_sdc_mlc.c`; uses architecture-specific MMIO/IO accessors (`gsc_*`, `in_8/out_8`), platform bus probing, and delayed auto-load of `"hp_sdc_mlc"` on hppa.  
Risks/study notes: complex lock interplay (`lock`, `ibf_lock`, `rtq_lock`, `hook_lock`) and mixed IRQ/tasklet contexts make queue state easy to misuse; timeouts convert reads into synthetic completion with `HP_SDC_ACT_DEAD`; transaction bytecode in `seq[]` is ABI-like and worth tracing carefully.

## `sources/bpf-next/drivers/input/serio/hp_sdc_mlc.c`
Purpose: glue layer binding the generic HIL MLC core to the HP SDC transport.  
Important symbols/configuration: global `hp_sdc_mlc` instance and private `hp_sdc_mlc_priv`; transport callbacks `hp_sdc_mlc_in()`, `hp_sdc_mlc_out()`, `hp_sdc_mlc_cts()`; ISR `hp_sdc_mlc_isr()` converts SDC HIL status/data pairs into `mlc->ipacket[]`.  
Dependencies/integration: depends directly on both `hil_mlc.c` exports and `hp_sdc.c` transaction/IRQ-hook APIs; `hp_sdc_mlc_init()` registers the MLC then claims the raw HIL IRQ hook.  
Risks/study notes: packet reconstruction is subtle because address bits are split across 5x status and HILDATA bytes; semaphore ownership (`isem`, `osem`, `csem`) is transport-visible and easy to deadlock if callback behavior changes; `emtestmode` provides a local echo/test path that alters normal hardware assumptions.

## `sources/bpf-next/drivers/input/serio/hyperv-keyboard.c`
Purpose: Hyper-V synthetic keyboard frontend that translates VMBus keyboard packets into serio scancodes.  
Important symbols/configuration: protocol structs for request/response/events; `hv_kbd_dev` with `started` gate and completion-based version negotiation; `hv_kbd_on_receive()` maps `IS_E0`, `IS_E1`, and `IS_BREAK` into XT set 1 style bytes.  
Dependencies/integration: depends on VMBus/Hyper-V core (`vmbus_open`, `vmbus_sendpacket`, `foreach_vmbus_pkt`) and exposes a `SERIO_8042_XL` port to normal keyboard stack.  
Risks/study notes: receive path trusts host framing after minimal validation; `started` is protected by spinlock and silently drops events before serio start; suspend/resume reopens the channel and renegotiates protocol, so handshake failures are the main lifecycle risk.

## `sources/bpf-next/drivers/input/serio/i8042-acpipnpio.h`
Purpose: x86/LoongArch/ia64 platform backend for `i8042.c`, covering legacy register access, ACPI/PNP discovery, and a large DMI quirk database.  
Important symbols/configuration: mutable globals for data/command ports and IRQs; `i8042_dmi_quirk_table[]` drives flags such as `SERIO_QUIRK_NOMUX`, `NOLOOP`, `RESET_ALWAYS`, `FORCENORESTORE`; PNP probes fill firmware IDs and fwnode state.  
Dependencies/integration: included by `i8042.h`; writes global policy knobs defined in `i8042.c` (`i8042_nomux`, `i8042_nopnp`, `i8042_reset`, etc.); uses DMI, PNP, ACPI, and x86 legacy presence checks.  
Risks/study notes: first-match DMI ordering is behavior-critical; this header carries substantial runtime logic and global state, not just constants; study `i8042_pnp_init()` and `i8042_check_quirks()` first because they decide most platform-specific behavior before controller probing.

## `sources/bpf-next/drivers/input/serio/i8042-io.h`
Purpose: minimal generic non-ACPI/non-platform-specialized i8042 backend using standard PC I/O ports.  
Important symbols/configuration: fixed register constants `0x60/0x64`, default IRQs, simple `inb/outb` helpers, and `i8042_platform_init()` that reserves the I/O region and forces `i8042_reset = I8042_RESET_ALWAYS`.  
Dependencies/integration: included via `i8042.h` on fallback architectures; consumed entirely by `i8042.c`.  
Risks/study notes: intentionally simple, but `request_region()` behavior and arch exclusions (`__sh__`, `__alpha__`) affect ownership semantics; useful as the baseline backend to compare against the more stateful platform headers.

## `sources/bpf-next/drivers/input/serio/i8042-ip22io.h`
Purpose: SGI IP22/HPC3-specific i8042 backend using `sgioc->kbdmouse` registers.  
Important symbols/configuration: shared IRQ `SGI_KEYBD_IRQ` for both KBD and AUX, direct register macros based on `sgioc`, and unconditional `I8042_RESET_ALWAYS` in init.  
Dependencies/integration: pulled in by `i8042.h` when `CONFIG_SGI_HAS_I8042`; consumed by core `i8042.c`.  
Risks/study notes: memory region reservation is disabled with `#if 0`, so ownership is implicit; both ports share one IRQ, which matters when reading `i8042_stop()` / interrupt synchronization in `i8042.c`.

## `sources/bpf-next/drivers/input/serio/i8042-jazzio.h`
Purpose: Jazz platform-specific i8042 backend using `jazz_kh` register block and distinct keyboard/mouse IRQs.  
Important symbols/configuration: `I8042_KBD_IRQ = JAZZ_KEYBOARD_IRQ`, `I8042_AUX_IRQ = JAZZ_MOUSE_IRQ`, direct register accessors, and no reset policy override in init.  
Dependencies/integration: included by `i8042.h` for `CONFIG_MACH_JAZZ`; otherwise just supplies macros/helpers to `i8042.c`.  
Risks/study notes: region reservation is also compiled out; compared with other backends this one is almost pure address/IRQ binding, so the interesting behavior still lives in `i8042.c`.

## `sources/bpf-next/drivers/input/serio/i8042-snirm.h`
Purpose: SNI RM platform i8042 backend using remapped MMIO plus board-specific IRQ assignments.  
Important symbols/configuration: dynamic `kbd_iobase`, per-board IRQ selection in `i8042_platform_init()`, and readb/writeb register helpers at offsets `0x60/0x64`.  
Dependencies/integration: included by `i8042.h` for `CONFIG_SNI_RM`; used by `i8042.c`.  
Risks/study notes: init maps MMIO but `i8042_platform_exit()` is empty, so the mapping is never explicitly torn down here; RM200 special case is the only visible hardware differentiation.

## `sources/bpf-next/drivers/input/serio/i8042-sparcio.h`
Purpose: SPARC platform backend for i8042, either via Open Firmware platform-device discovery or hardcoded JavaStation values.  
Important symbols/configuration: mutable IRQ globals, `kbd_iobase`, OF child-name matching for `"kb_ps2"/"keyboard"` and `"kdmouse"/"mouse"`, `i8042_is_mr_coffee()` JavaStation detection.  
Dependencies/integration: included by `i8042.h` on `CONFIG_SPARC`; depends on OF/platform APIs and sets `I8042_RESET_ALWAYS`.  
Risks/study notes: probe success depends on OF tree naming conventions; partial initialization is possible if one child is found and the other is not, with cleanup handled manually; this header is a full mini-driver embedded into the i8042 backend layer.

## `sources/bpf-next/drivers/input/serio/i8042.c`
Purpose: main Linux i8042 controller driver implementing controller init/reset, AUX/KBD/MUX probing, interrupt handling, serio port creation, suspend/resume, and debug/filter hooks.  
Important symbols/configuration: module params (`nokbd`, `noaux`, `nomux`, `reset`, `direct`, `noloop`, `forcenorestore`, etc.); global controller state (`i8042_ctr`, `i8042_initial_ctr`, `i8042_mux_present`); core routines `i8042_command()`, `i8042_handle_data()`, `i8042_check_aux()`, `i8042_check_mux()`, `i8042_controller_init()/reset()/resume()`.  
Dependencies/integration: consumes platform backend from `i8042.h`, exports `i8042_lock_chip`, `i8042_unlock_chip`, and filter install/remove APIs, and registers serio ports used by keyboard/mouse drivers and `libps2`.  
Risks/study notes: behavior is heavily platform- and quirk-dependent; controller commands must serialize against port writes via `i8042_mutex`; mux and AUX probing include heuristic fallbacks and BIOS workarounds, so reproducing exact probe decisions requires following module params plus backend header state.

## `sources/bpf-next/drivers/input/serio/i8042.h`
Purpose: shared internal header selecting the platform backend and defining common constants and debug helpers for `i8042.c`.  
Important symbols/configuration: backend include switch, timeout/buffer/mux constants, `dbg()` / `filter_dbg()` macros gated by `DEBUG` and runtime `i8042_debug`.  
Dependencies/integration: bridges `i8042.c` to exactly one backend header; debug helpers reference globals from `i8042.c` such as `i8042_debug`, `i8042_unmask_kbd_data`, and `i8042_start_time`.  
Risks/study notes: small file but central to understanding build-time architecture selection; debug filtering intentionally masks keyboard data when a driver is bound unless `unmask_kbd_data` is enabled.

## `sources/bpf-next/drivers/input/serio/ioc3kbd.c`
Purpose: SGI IOC3 PS/2 serio driver exposing separate keyboard and auxiliary ports from IOC3 registers.  
Important symbols/configuration: `ioc3kbd_data` bundles register block, two serio ports, existence flags, and shared IRQ; `ioc3kbd_wait()` polls write-pending bits; ISR reads `k_rd` and `m_rd` and forwards up to three bytes per register via `ioc3kbd_process_data()`.  
Dependencies/integration: platform driver using `devm_platform_ioremap_resource()`, `platform_get_irq()`, and serio core.  
Risks/study notes: IRQ is requested after registering the serio ports, so a failure path unregisters ports explicitly; existence flags are only toggled by serio start/stop, meaning hardware bytes are discarded until upper layers open the ports.

## `sources/bpf-next/drivers/input/serio/libps2.c`
Purpose: generic PS/2 protocol helper library for command serialization, ACK/NAK handling, response collection, and common interrupt-side parsing.  
Important symbols/configuration: `ps2_sendbyte()`, `ps2_command()`, `__ps2_command()`, `ps2_sliced_command()`, `ps2_interrupt()`, `ps2_init()`; internal flag machine (`PS2_FLAG_ACK`, `CMD`, `WAITID`, `PASS_NOACK`, etc.) and command constants like `PS2_CMD_GETID` and `PS2_CMD_RESET_BAT`.  
Dependencies/integration: uses serio pause/continue RX controls and optional shared `ps2_cmd_mutex` supplied by the port, which makes it integrate especially tightly with `i8042.c`.  
Risks/study notes: correctness depends on driver-provided `pre_receive_handler` and `receive_handler`; GETID/reset contain device-specific workarounds that can change timeout behavior; this file is protocol-critical for most PS/2 device drivers even though it is transport-agnostic.

## `sources/bpf-next/drivers/input/serio/maceps2.c`
Purpose: SGI O2 MACE PS/2 controller driver exposing two serio ports via a platform device wrapper.  
Important symbols/configuration: static `port_data[2]`, `maceps2_port[2]`, and synthetic `maceps2_device`; per-port open requests IRQ and toggles control bits, write polls `PS2_STATUS_TX_EMPTY`, RX ISR forwards bytes without error decoding.  
Dependencies/integration: depends on MACE hardware globals and platform-device self-registration; integrates with serio as two `SERIO_8042` ports.  
Risks/study notes: global static design assumes a single controller instance; interrupts are requested only on port open rather than probe; timeout/error reporting is minimal, so transport faults mostly surface as failed writes or missing input.

## `sources/bpf-next/drivers/input/serio/olpc_apsp.c`
Purpose: OLPC AP/SP bridge that demultiplexes keyboard and touchpad traffic carried through Marvell security-processor registers instead of a real PS/2 controller.  
Important symbols/configuration: register offsets and port tags (`KEYBOARD_PORT`, `TOUCHPAD_PORT`); `olpc_apsp_write()` waits for command FIFO space; shared IRQ `olpc_apsp_rx()` selects serio target from upper byte and wakes the system.  
Dependencies/integration: platform/of driver using MMIO resources and one IRQ; registers one translated keyboard port (`SERIO_8042_XL`) and one auxiliary/touchpad port (`SERIO_8042`).  
Risks/study notes: open/close reference counting gates a single hardware interrupt source for two ports; write path busy-waits for up to 50 ms; firmware/protocol coupling is strong because register semantics are custom, not standard PS/2 controller behavior.

## `sources/bpf-next/drivers/input/serio/parkbd.c`
Purpose: parallel-port adapter driver bit-banging XT/AT keyboard signals through parport control/status lines.  
Important symbols/configuration: module params `port` and `mode`; global transmit/receive shift state (`parkbd_buffer`, `parkbd_counter`, `parkbd_writing`); interrupt callback from parport clocks bits in or out.  
Dependencies/integration: depends on parport core and exposes one serio port whose type is `SERIO_8042` for AT mode or `0` for XT mode.  
Risks/study notes: implementation is entirely global and single-device; timing relies on parport IRQ cadence and `jiffies` timeouts; good file for studying legacy bit-serial emulation rather than reusable serio design.

## `sources/bpf-next/drivers/input/serio/pcips2.c`
Purpose: PCI-attached PS/2 keyboard/mouse interface driver, apparently for Mobility Electronics docking hardware.  
Important symbols/configuration: fixed three-register layout, `pcips2_write()` waits for TX empty, ISR drains RX FIFO and synthesizes parity from both status bit and byte bitcount, `pcips2_open()` enables RX IRQs after claiming shared PCI IRQ.  
Dependencies/integration: PCI driver matched on vendor/device/class tuples; registers one serio port per PCI function.  
Risks/study notes: parity flag logic is unusual and worth checking against hardware documentation; TX path is pure busy-wait; probe allocates separate `pcips2_data` and `serio`, but only `pcips2_data` is freed on remove because serio ownership transfers to serio core unregister path.

## `sources/bpf-next/drivers/input/serio/ps2-gpio.c`
Purpose: bit-banged PS/2 serio driver using two GPIOs and an interrupt source, supporting RX and optional host-to-device TX.  
Important symbols/configuration: timing constants derived from PS/2 clock bounds; `ps2_gpio_data` tracks RX/TX bit state and timestamps; `ps2_gpio_irq_rx()` and `ps2_gpio_irq_tx()` implement protocol state machines; `write-enable` device property toggles transmit support.  
Dependencies/integration: platform/of driver using GPIO descriptors, one IRQ, workqueue-delayed TX start, completions, and serio core.  
Risks/study notes: timing assumptions are strict and depend on non-sleeping GPIOs plus hard IRQ delivery; error recovery retransmits with `PS2_CMD_RESEND`; because RX/TX share one IRQ-driven state machine, this file is the most timing-sensitive transport in the set.

## `sources/bpf-next/drivers/input/serio/ps2mult.c`
Purpose: serio-level multiplexer driver that turns one RS232 PS2MULT transport into separate keyboard and mouse serio child ports.  
Important symbols/configuration: framing/control bytes (`PS2MULT_ESCAPE`, selectors, session start/end); `ps2mult` tracks current input/output port and escape state; child ports write by first selecting a target and escaping control bytes when necessary.  
Dependencies/integration: binds to a parent serio device with `SERIO_RS232`/`SERIO_PS2MULT`, opens that parent through serio core, then registers two child `SERIO_8042` ports.  
Risks/study notes: protocol correctness depends on maintaining `in_port`/`out_port` state under spinlock; disconnect relies on serio core to handle child ports; good example of serio-to-serio protocol adaptation rather than hardware control.

## `sources/bpf-next/drivers/input/serio/q40kbd.c`
Purpose: Q40/m68k PS/2 keyboard controller driver exposing a single serio keyboard port.  
Important symbols/configuration: `q40kbd_interrupt()` reads `KEYCODE_REG` when keyboard IRQ bit is set and always unlocks keyboard afterward; `q40kbd_open()` enables hardware IRQ after flushing stale bytes; `q40kbd_stop()` disables IRQs.  
Dependencies/integration: platform driver on Q40 hardware registers and one fixed IRQ; serio port is `SERIO_8042`.  
Risks/study notes: no write method, so this is input-only; locking scope is narrow and hardware-specific register sequencing is central; remove path depends on serio unregister invoking close before IRQ is freed.

## `sources/bpf-next/drivers/input/serio/rpckbd.c`
Purpose: Acorn RiscPC keyboard controller driver with explicit RX/TX IRQ handling around IOMD registers.  
Important symbols/configuration: `rpckbd_write()` waits for TX-ready bit in `IOMD_KCTRL`; `rpckbd_rx()` drains all pending bytes; `rpckbd_open()` resets the keyboard state machine and requests both IRQs.  
Dependencies/integration: platform driver named `"kart"`; exposes one `SERIO_8042` port.  
Risks/study notes: transmit IRQ handler is effectively a stub, implying it is only needed for hardware acknowledgement/ownership; memory ownership is split between `serio` and separate `rpckbd_data`, with only the latter freed explicitly on remove.

## `sources/bpf-next/drivers/input/serio/sa1111ps2.c`
Purpose: SA1111 PS/2 controller driver handling buffered TX, RX/TX IRQs, low-level line testing, and serio registration.  
Important symbols/configuration: `ps2if` stores ring buffer state, IRQs, mapped base, and SA1111 device pointer; RX ISR reports framing/parity via `SERIO_FRAME`/`SERIO_PARITY`; `ps2_test()` verifies line-drive behavior before registering the serio port.  
Dependencies/integration: SA1111 bus driver using `sa1111_enable_device()`, `sa1111_get_irq()`, and parent-provided mapping; exports one `SERIO_8042` port per SA1111 PS2 device.  
Risks/study notes: probe temporarily enables hardware and performs a custom electrical self-test before exposing the port; TX buffering is only four bytes deep; this is a good study case for a richer non-i8042 PS/2 controller with explicit hardware validation.

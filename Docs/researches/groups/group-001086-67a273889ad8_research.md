## `sources/bpf-next/drivers/char/ipmi/ipmi_si_mem_io.c`
- Purpose: memory-mapped I/O backend for the IPMI system-interface layer; fills `struct si_sm_io` function pointers and maps/releases register space.
- Important symbols: `intf_mem_in{b,w,l}()` and `intf_mem_out{b,w,l}()` implement 8-bit logical register access over 1/2/4-byte physical registers using `regspacing` and `regshift`; optional `mem_inq()/mem_outq()` exists behind `#ifdef readq`.
- Setup flow: `ipmi_si_mem_setup()` validates `addr_data` and `regsize`, requests each register region separately with `request_mem_region()`, computes a minimal `mapsize`, `ioremap()`s the span, then installs `io_cleanup = mem_cleanup`.
- Dependencies/integration: depends on Linux MMIO helpers from `<linux/io.h>` and `ipmi_si.h`; used by higher-level discovery code such as PCI/platform paths when `addr_space == IPMI_MEM_ADDR_SPACE`.
- Risks/study notes: `intf_mem_outw()` uses `writeb()` despite 2-byte register mode, unlike `outl()/outq()` for larger widths; worth checking if intentional for hardware semantics. Region claiming is per-register to tolerate disjoint ACPI reservations.

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_parisc.c`
- Purpose: PA-RISC platform hook that discovers a fixed KCS-style IPMI SI device from parisc hardware descriptors.
- Important symbols: `ipmi_parisc_probe()` constructs a stack `si_sm_io` with `ipmi_kcs_si_info`, `SI_DEVICETREE`, memory address space, 1-byte registers/spacing, no IRQ, then calls `ipmi_si_add_smi()`.
- Integration role: `ipmi_si_parisc_init()`/`shutdown()` wrap `register_parisc_driver()` and `unregister_parisc_driver()`; `ipmi_parisc_tbl` matches specific parisc IDs.
- Dependencies: parisc bus APIs, `ipmi_si.h`, and core SI registration/removal functions.
- Risks/study notes: this path hardcodes KCS, byte-wide MMIO, and polling-only behavior; there is no runtime property decoding beyond `dev->hpa.start`.

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_pci.c`
- Purpose: PCI enumeration path for SI-class IPMI devices.
- Important symbols: module param `trypci`; `ipmi_pci_probe_regspacing()` probes KCS register spacing by temporarily setting up I/O, writing an invalid command, and checking whether status reads back nonzero.
- Probe flow: `ipmi_pci_probe()` rejects blacklist matches, maps PCI class to `ipmi_{smic,kcs,bt}_si_info`, enables the device via `pcim_enable_device()`, chooses `ipmi_si_port_setup` vs `ipmi_si_mem_setup` from BAR0 flags, sets IRQ info, logs configuration, then calls `ipmi_si_add_smi()`.
- Dependencies/integration: depends on PCI core and the generic SI port/mem setup helpers; exports init/shutdown wrappers around `pci_register_driver()`.
- Risks/study notes: unknown PCI class returns `-ENOMEM`, which looks semantically odd. Regspacing probing actively writes hardware and assumes nonzero status indicates the correct spacing.

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_platform.c`
- Purpose: platform-bus discovery path for SI IPMI devices across generic platform resources, Device Tree, ACPI, and DMI-backed platform devices.
- Important configuration: module params `tryplatform`, `tryacpi`, `tryopenfirmware`, `trydmi` gate individual discovery sources.
- Important symbols: `platform_ipmi_probe()` reads firmware/device properties (`addr-source`, `ipmi-type`, `reg-size`, `reg-shift`, `slave-addr`), extracts resources via `ipmi_get_info_from_resources()`, sets IRQ, then calls `ipmi_si_add_smi()`; `of_ipmi_probe()` and `acpi_ipmi_probe()` implement source-specific parsing.
- ACPI specifics: `_IFT` selects KCS/SMIC/BT, `_GPE` can install an ACPI GPE handler via `acpi_gpe_irq_setup()`, and `request_module_nowait("acpi_ipmi")` is triggered after successful probing.
- Integration role: `ipmi_probe()` tries OF first, then ACPI, then generic platform properties; `ipmi_platform_driver` binds named pseudo-devices like `dmi-ipmi-si`, `hardcode-ipmi-si`, `hotmod-ipmi-si`.
- Risks/study notes: `platform_ipmi_probe()` ignores the return value of `ipmi_si_add_smi()` and always returns `0`, which can hide registration failures. Resource spacing inference only looks at the first two same-type resources.

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_port_io.c`
- Purpose: port-I/O backend for SI interfaces using x86-style `inb/outb` accessors.
- Important symbols: `port_in{b,w,l}()` and `port_out{b,w,l}()` apply `regspacing`/`regshift` and expose logical byte access; `port_cleanup()` releases each claimed port region.
- Setup flow: `ipmi_si_port_setup()` validates `addr_data`, selects accessors by `regsize` (1/2/4 only), requests each register port separately with `request_region()`, and installs `io_cleanup`.
- Dependencies/integration: paired with `ipmi_si_mem_setup()`; used when higher-level discovery selects `IPMI_IO_ADDR_SPACE`.
- Risks/study notes: same “request each register separately” pattern as MMIO path to avoid disjoint firmware reservations. No 8-byte port mode support.

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_sm.h`
- Purpose: common ABI between the upper SI policy layer and low-level per-interface state machines.
- Important symbols: opaque `struct si_sm_data`; `enum si_sm_result` encodes scheduler decisions and terminal states; `struct si_sm_handlers` defines the state-machine vtable (`init_data`, `start_transaction`, `get_result`, `event`, `detect`, `cleanup`, `size`).
- Integration role: upper layers can bind any implementation that exports a `si_sm_handlers` instance; this header declares `kcs_smi_handlers`, `smic_smi_handlers`, and `bt_smi_handlers`.
- Dependencies: includes `ipmi_si.h` for shared SI types such as `struct si_sm_io`.
- Study notes: comments document exact contracts, especially error returns and timing semantics for `event()`. This file is the key interface boundary for SI extensibility.

## `sources/bpf-next/drivers/char/ipmi/ipmi_smic_sm.c`
- Purpose: concrete SMIC state-machine implementation for the SI core.
- Important symbols/config: `smic_debug` module param controls logging; `enum smic_states` models write/read/error phases; buffer sizes are capped at 80 bytes; retry budget is `SMIC_MAX_ERROR_RETRIES`, timeout is `SMIC_RETRY_TIMEOUT`.
- Core logic: `start_smic_transaction()` validates request size and initializes write/read cursors; `smic_event()` drives the protocol by reading flags/status, emitting SMIC control codes, transferring bytes, handling timeouts, and returning `enum si_sm_result`.
- Dependencies/integration: uses `struct si_sm_io` byte accessors from the transport backend and exports `const struct si_sm_handlers smic_smi_handlers`.
- Risks/study notes: error recovery restarts from the original request until retry budget is exhausted, then moves to `SMIC_HOSED`. `smic_detect()` only rejects the obvious bogus-address case (`flags == 0xff`), so detection is intentionally shallow.

## `sources/bpf-next/drivers/char/ipmi/ipmi_ssif.c`
- Purpose: full SSIF host-side IPMI transport over SMBus/I2C, including discovery, probing, async request/response flow, multipart transfers, alerts, stats, sysfs exposure, and platform/DMI integration.
- Important symbols/config: many module params (`addr[]`, `adapter_name[]`, `slave_addrs[]`, `alerts_broken`, `dbg[]`, `dbg_probe`, `tryacpi`, `trydmi`); `struct ssif_info` is the main runtime state, containing message queues, timers, thread state, multipart buffers, capabilities, and stats.
- Core transport flow: `sender()` queues one outstanding `ipmi_smi_msg`; `start_send()`/`start_resend()` encode single vs multipart SMBus writes; `msg_written_handler()` schedules response fetch; `msg_done_handler()` assembles multipart reads, updates driver state (`SSIF_GETTING_FLAGS`, `...EVENTS`, `...MESSAGES`), and delivers messages upward.
- Discovery/probe: supports hardcoded, SMBIOS/DMI, ACPI, and sysfs-created clients via `new_ssif_client()` and the `ssif_infos` list; `ssif_probe()` validates presence with `Get Device ID`, reads interface capabilities, tests multipart semantics (`cmd=8` vs zero-length end), enables event buffer/alerts when possible, starts a kernel thread, creates sysfs stats, then `ipmi_register_smi()`.
- Dependencies/integration: depends on I2C/SMBus, ACPI, DMI, IPMI core (`ipmi_register_smi`, `ipmi_smi_msg_received`, watchdog/event hooks), timers, kthread infrastructure, and platform driver registration for DMI pseudo-devices.
- Risks/study notes: large concurrency surface with spinlocks, timers, alerts, and a worker thread. Only one queued outgoing message (`waiting_msg`) is supported. `shutdown_ssif()` busy-waits on `ssif_state != SSIF_IDLE`. Duplicate-interface resolution prefers ACPI over SMBIOS.

## `sources/bpf-next/drivers/char/ipmi/ipmi_watchdog.c`
- Purpose: Linux watchdog driver implemented on top of the IPMI watchdog timer commands.
- Important configuration: module params include `ifnum_to_use`, `timeout`, `pretimeout`, `panic_wdt_timeout`, `action`, `preaction`, `preop`, `start_now`, and `nowayout`; string params are parsed through custom `kernel_param_ops`.
- Core logic: `_ipmi_set_timeout()` builds `IPMI_WDOG_SET_TIMER` requests with action/pretimeout fields, sends them synchronously, and optionally forces a heartbeat; `_ipmi_heartbeat()` issues `IPMI_WDOG_RESET_TIMER`, with retry logic if the BMC lost watchdog state (`IPMI_WDOG_TIMER_NOT_INIT_RESP`).
- User-facing integration: exposes `/dev/watchdog` through `miscdevice`, handles standard watchdog ioctls/read/write/poll/fasync, and uses `expect_close == 42` for the classic magic-close convention.
- Event integration: registers an `ipmi_user` with callbacks for normal responses, watchdog pretimeout, and panic; also registers an `ipmi_smi_watcher` so the watchdog follows SMI interface hotplug. Reboot and panic notifiers extend or disable the timer as appropriate.
- Risks/study notes: heavy shared global state guarded by `ipmi_watchdog_mutex`; only one watchdog user/interface is supported. `module_param(pretimeout, timeout, 0644)` and `module_param(panic_wdt_timeout, timeout, 0644)` reuse the `timeout` type macro form, which is easy to misread but expands to `param_check_timeout`.

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc.c`
- Purpose: shared KCS BMC core that brokers hardware devices and consumer drivers.
- Important symbols: exported helpers for register access (`kcs_bmc_read_data`, `...write_status`, `...update_status`), interrupt dispatch (`kcs_bmc_handle_event`), exclusive client binding (`kcs_bmc_enable_device` / `disable_device`), and driver/device registration.
- Integration role: maintains global device and driver lists under `kcs_bmc_lock`; when a device or driver appears, it calls `drv->ops->add_device()` / `remove_device()` to connect them.
- Dependencies: relies on hardware-specific `kcs_bmc_device_ops` and consumer-side `kcs_bmc_client` / `kcs_bmc_driver`.
- Risks/study notes: only one active client may own a device at a time; add/remove callbacks are best-effort, with errors logged but not rolled back across already-processed drivers.

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc.h`
- Purpose: base data definitions for KCS BMC devices.
- Important symbols: event bits `KCS_BMC_EVENT_TYPE_OBE`/`IBF`, status bits `KCS_BMC_STR_*`, register layout `struct kcs_ioreg`, and `struct kcs_bmc_device` containing the device handle, channel, register offsets, ops table, and active client.
- Integration role: shared by both transport backends (`aspeed`, `npcm7xx`) and consumers (`cdev_ipmi`, `serio`).
- Study notes: this header is intentionally minimal; operational APIs live in `kcs_bmc_client.h` and `kcs_bmc_device.h`.

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc_aspeed.c`
- Purpose: Aspeed LPC-based KCS BMC hardware backend.
- Important symbols/config: large register map for AST24xx/25xx/26xx LPC blocks; `struct aspeed_kcs_bmc` adds a `regmap`, optional upstream SerIRQ configuration, and an OBE polling timer because some hardware lacks OBE interrupts.
- Core logic: `aspeed_kcs_set_address()` programs LPC I/O decode differently per KCS channel; `aspeed_kcs_config_upstream_irq()` maps DT interrupt type/ID into SerIRQ configuration; `aspeed_kcs_irq_mask_update()` enables IBF IRQs and emulates OBE notifications via polling; `aspeed_kcs_enable_channel()` toggles channel enable bits.
- Probe flow: determines channel from DT register offsets, reads `aspeed,lpc-io-reg` and optional `aspeed,lpc-interrupts`, gets parent syscon regmap, configures addresses and IRQs, enables the channel, then registers the KCS device with `kcs_bmc_add_device()`.
- Dependencies/integration: platform driver matched by DT compatibles; integrates upward through the generic KCS core.
- Risks/study notes: channel 3 forbids explicit status-address configuration. OBE handling is partly synthetic and timer-based, so client code must tolerate races around OBF clearing.

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc_cdev_ipmi.c`
- Purpose: userspace-facing IPMI-over-KCS BMC consumer that exposes each KCS channel as a misc char device.
- Important symbols: `struct kcs_bmc_ipmi` holds protocol phase, error code, input/output buffers, wait queue, and backing `miscdevice`; `enum kcs_ipmi_phases` models KCS write/read/abort/error handling.
- Protocol logic: interrupt callback `kcs_bmc_ipmi_event()` inspects IBF/CMD-DAT and dispatches to `kcs_bmc_ipmi_handle_cmd()` or `..._handle_data()`; reads collect a full host request and transition to `KCS_PHASE_WAIT_READ`; writes install the response and start `KCS_PHASE_READ`.
- User interface: `open()` claims the KCS device, `read()` blocks until a host request is complete, `write()` submits the IPMI response, and `ioctl()` supports `IPMI_BMC_IOCTL_SET_SMS_ATN`, `...CLEAR_SMS_ATN`, and `...FORCE_ABORT`.
- Dependencies/integration: registers itself as a `kcs_bmc_driver`; each discovered KCS device gets a `miscdevice` named `ipmi-kcs<channel>`.
- Risks/study notes: phase transitions are strict; out-of-sequence host behavior forces abort/error status. Buffer size is fixed at 1000 bytes, larger than normal IPMI payloads, mainly for safety margin.

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc_client.h`
- Purpose: consumer-side API for KCS BMC devices.
- Important symbols: `struct kcs_bmc_driver_ops` (`add_device`, `remove_device`), `struct kcs_bmc_driver`, `struct kcs_bmc_client_ops` (`event`), and `struct kcs_bmc_client`.
- Integration role: lets higher-level consumers register for all KCS devices and lets a single runtime client bind to one device for interrupt-driven I/O.
- Study notes: also exposes the core access/manipulation helpers and event-mask API used by consumers.

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc_device.h`
- Purpose: hardware-backend API for KCS BMC devices.
- Important symbols: `struct kcs_bmc_device_ops` with IRQ-mask management and byte I/O hooks; declarations for `kcs_bmc_handle_event()`, `kcs_bmc_add_device()`, `kcs_bmc_remove_device()`.
- Integration role: hardware drivers implement this vtable and then register `struct kcs_bmc_device` with the core.
- Study notes: this is the backend-facing half of the KCS BMC split; paired with `kcs_bmc_client.h`.

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc_npcm7xx.c`
- Purpose: Nuvoton NPCM7xx KCS BMC hardware backend.
- Important symbols: `struct npcm7xx_kcs_reg` maps per-channel register offsets; `struct npcm7xx_kcs_bmc` adds a parent `regmap` and selected register table entry.
- Core logic: per-channel `io_inputb/io_outputb/io_updateb` wrappers use regmap; `npcm7xx_kcs_irq_mask_update()` toggles OBE/IBF interrupt enables; `npcm7xx_kcs_enable_channel()` controls host and local IRQ enable bits; `npcm7xx_kcs_probe()` reads DT property `kcs_chan`, configures IRQ, enables the channel, and registers with the KCS core.
- Dependencies/integration: platform driver bound by `"nuvoton,npcm750-kcs-bmc"`; integrates upward identically to the Aspeed backend.
- Risks/study notes: channel selection is purely DT-driven; there is no dynamic register-offset detection. Unlike Aspeed, OBE IRQ support appears native.

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc_serio.c`
- Purpose: serio adapter over a KCS BMC device, exposing host-written KCS bytes as serio interrupts.
- Important symbols: `struct kcs_bmc_serio` couples a `kcs_bmc_client` with a dynamically created `struct serio`; event callback reads KCS status/data and feeds `serio_interrupt()`.
- Integration role: registers as a `kcs_bmc_driver`; each KCS device gets a serio port with `SERIO_8042` type. `open()`/`close()` claim and release the KCS device.
- Dependencies: serio subsystem plus KCS BMC core/client APIs.
- Risks/study notes: it only handles IBF-driven input path; no richer protocol translation is done. Port allocation uses raw `kzalloc` because serio owns the lifetime.

## `sources/bpf-next/drivers/char/ipmi/ssif_bmc.c`
- Purpose: BMC-side SSIF implementation that exposes inbound host IPMI requests and outbound responses to userspace via a misc char device while acting as an I2C slave.
- Important symbols/config: `struct ssif_bmc_ctx` tracks I2C slave state, request/response buffers, response timeout, multipart progress, busy/aborting flags; state machine is `enum ssif_state`. Optional KUnit tests compile under `CONFIG_SSIF_IPMI_BMC_KUNIT_TEST`.
- Core logic: I2C slave callback `ssif_bmc_cb()` dispatches SMBus events to state handlers for start/read/write/stop. Write-side transactions assemble single- or multipart SSIF requests with optional PEC validation; read-side transactions emit single- or multipart responses, including PEC generation.
- User interface: misc device `ipmi-ssif-host`; `read()` blocks until a full request is available, `write()` submits a response, `poll()` signals pending requests, `open()` enforces single-user access.
- Timeout/integration role: `handle_request()` marks the BMC busy and arms a 500 ms timer; if userspace does not provide a response in time, `response_timeout()` clears busy and forces the protocol into an abort/retry path for the next valid start command.
- Risks/study notes: protocol handling is highly stateful and depends on correct busy/abort transitions. The KUnit suite covers several restart/abort/timeout edge cases, which is useful for understanding intended behavior.

## `sources/bpf-next/drivers/char/lp.c`
- Purpose: generic parallel-port printer driver built on the parport subsystem, with optional IEEE 1284 status readback and optional console support.
- Important symbols/config: global `lp_table[LP_NO]` holds per-printer state; module/boot params include `parport=` selection and `reset`; low-level access is abstracted through parport macros and helpers like `lp_claim_parport_or_block()`, `lp_negotiate()`, and `lp_check_status()`.
- Core logic: `lp_write()` copies user data into a kernel buffer, claims the parport, negotiates the best mode (`ECP` if supported, else compatibility), writes via `parport_write()`, and handles status/errors, preemption, and nonblocking behavior. `lp_read()` optionally reads printer status/data in nibble mode when `CONFIG_PARPORT_1284` is enabled.
- User/kernel integration: registers a char device on major `LP_MAJOR`, creates `printer` class devices `lpN`, implements a wide legacy ioctl surface (`LP*`, timeout ioctls with compat handling), and can bind `lp0` as a console if the port is safe in interrupt context.
- Dependencies: parport core, IEEE1284 negotiation helpers, legacy `linux/lp.h` ABI, wait queues, compat ioctl plumbing.
- Risks/study notes: legacy driver with many compatibility behaviors and special flags (`LP_ABORT`, `LP_ABORTOPEN`, `LP_CAREFUL`). Error handling mixes polling and interrupt-driven modes, and the interface semantics intentionally preserve old userspace expectations.

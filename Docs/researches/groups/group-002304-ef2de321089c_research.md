## `sources/bpf-next/drivers/misc/genwqe/card_ddcb.c`
- Purpose: core GenWQE DDCB queue engine. It allocates request wrappers, manages the ring of hardware DDCBs, computes/validates iCRC/vCRC, waits for completion, purges timed-out work, owns the queue worker thread, and wires PF/VF IRQ handlers plus service-layer bring-up/teardown.
- Important symbols/configuration: `queue_empty()`, `queue_enqueued_ddcbs()`, `queue_free_ddcbs()` define the ring semantics with one-slot-empty full detection; `enqueue_ddcb()` uses `cmpxchg()` on `icrc_hsi_shi_32` and either links via `DDCB_NEXT_BE32` or “taps” the queue through `IO_QUEUE_OFFSET`; `genwqe_check_ddcb_queue()` is the completion path; `__genwqe_enqueue_ddcb()`, `__genwqe_wait_ddcb()`, `__genwqe_purge_ddcb()`, `__genwqe_execute_raw_ddcb()` are the exported execution lifecycle.
- Dependencies/integration: relies heavily on `struct ddcb` layout/macros from `card_ddcb.h`, MMIO/DMA helpers from `card_base.h`/`card_utils.c`, Linux waitqueues/spinlocks/kthreads/MSI, and request state embedded in `struct ddcb_requ`/`struct genwqe_ddcb_cmd`. `card_dev.c` calls into the raw/translated execute path; debugfs/sysfs observe queue state.
- Risks/study notes: correctness depends on big-endian field handling and barrier placement (`wmb()`, `barrier()`); timeout/purge paths are subtle because hardware may have fetched but not completed; `queue_wake_up_all()` appears to wake `ddcb_waitqs[queue->ddcb_act]` repeatedly instead of iterating `i`, worth checking; several comments note soft-lockup risk and hardware-version quirks (`xdir`, ATS vs old ASIV layout).

## `sources/bpf-next/drivers/misc/genwqe/card_ddcb.h`
- Purpose: ABI-like definition of the GenWQE Device Driver Control Block and scatter-gather entries, plus the interlock/CRC constants that both software and hardware must agree on.
- Important symbols/configuration: packed `struct ddcb` is big-endian and overlays old `__asiv[104]` with new ATS-aware `{ ats_64, asiv[96] }`; `DDCB_*_BE32` encode SHI/HSI bit operations in 32-bit compare-and-swap form; `ICRC_LENGTH(n)` and `VCRC_LENGTH(n)` drive checksum coverage.
- Dependencies/integration: included by queue code, char-device fixup code, debugfs dumps, and any command-building code. `struct sg_entry` plus `SG_CHAINED/SG_DATA/SG_END_LIST` are consumed by SGL setup in `card_utils.c`.
- Risks/study notes: this header is hardware contract material. Packed layout, mixed unions, endian annotations, and ATS/legacy dual format mean any field offset mistake would corrupt device communication.

## `sources/bpf-next/drivers/misc/genwqe/card_debugfs.c`
- Purpose: debugfs surface for live and saved FFDC/register dumps, queue state, timers, VF configuration, and driver/card metadata.
- Important symbols/configuration: `curr_dbg_uidn_show()`/`prev_dbg_uidn_show()` expose FFDC buffers; `curr_regs_show()`/`prev_regs_show()` dump FIR/FEC-style registers; `ddcb_info_show()` prints queue stats, queue MMIO registers, and per-DDCB summary; `genwqe_init_debugfs()` creates PF-only vs VF-visible nodes.
- Dependencies/integration: depends on FFDC helpers from `card_utils.c`, queue/register state from `struct genwqe_dev` and `struct ddcb_queue`, and Linux `seq_file`/`debugfs`. It is observational only but valuable for diagnosing failures found in `card_ddcb.c`.
- Risks/study notes: debugfs output reads live registers and queue memory without deep synchronization, so snapshots may be inconsistent under load; `curr_regs_show()` allocates but never frees `regs`, which looks like a leak in the read handler.

## `sources/bpf-next/drivers/misc/genwqe/card_dev.c`
- Purpose: `/dev/genwqe*` character-device interface for userspace control, including register IO, DDCB execution, flash update/read, DMA buffer `mmap()`, and user-memory pinning/fixups.
- Important symbols/configuration: file-tracking helpers (`genwqe_add_file`, `genwqe_del_file`), DMA map/pin tracking lists, `genwqe_mmap()` for coherent DMA buffers, `ddcb_cmd_fixups()` for ATS/user-address translation into flat DMA or generated SGLs, and `genwqe_ioctl()` dispatch for all user APIs.
- Dependencies/integration: calls queue execution functions from `card_ddcb.c`; uses mapping/SGL helpers from `card_utils.c`; exposes sysfs/debugfs-backed `struct genwqe_dev` created via `genwqe_device_create()`. Flash paths construct DDCBs directly using the layout from `card_ddcb.h`.
- Risks/study notes: user-pointer handling is the main risk surface. Fixups mutate command ASIV in place, so copy-back intentionally excludes ASIV; cleanup on partial failures is important and handled by `ddcb_cmd_cleanup()`. Flash IO is version-conditional and mixes raw endian stores into ASIV fields, so it is worth tracing carefully when studying compatibility.

## `sources/bpf-next/drivers/misc/genwqe/card_sysfs.c`
- Purpose: sysfs attributes for card identity, state, timers, temperature, bitstream selection, and reload requests.
- Important symbols/configuration: read-only attributes include `status`, `appid`, `version`, `type`, `tempsens`, `freerunning_timer`, `queue_working_time`, `base_clock`, `curr_bitstream`; writable PF-only controls are `next_bitstream` and `reload_bitstream`. `genwqe_is_visible()` hides privileged attributes from VFs.
- Dependencies/integration: reads MMIO via `__genwqe_readq()`, uses cached `cd->softreset`, and is installed through `device_create_with_groups()` in `card_dev.c`.
- Risks/study notes: writes here change device boot/reload behavior, but the file only sets state/register values and expects broader driver lifecycle to act on them. Comments explicitly document unreliable old CPLD behavior for `curr_bitstream`.

## `sources/bpf-next/drivers/misc/genwqe/card_utils.c`
- Purpose: low-level utility layer for MMIO access, custom CRC32, DMA-coherent allocation, user-page pinning/mapping, GenWQE SGL construction, FFDC extraction, VF-window access, and card reset/setup helpers.
- Important symbols/configuration: `__genwqe_readq/writeq/readl/writel()` are raw big-endian MMIO accessors with fault injection hooks; `genwqe_init_crc32()`/`genwqe_crc32()` implement the hardware polynomial not provided by generic kernel CRCs; `genwqe_user_vmap()/vunmap()` pin and DMA-map user pages; `genwqe_alloc_sync_sgl()/setup_sgl()/free_sync_sgl()` build the GenWQE chained 8-entry SGL format.
- Dependencies/integration: used by nearly every GenWQE source file. Queue code depends on MMIO and DMA allocation; char-device code depends on user mapping/SGL helpers; debugfs depends on FFDC readers; sysfs depends on clock/type helpers.
- Risks/study notes: lots of hardware-contract logic lives here despite the “utils” name. Pay attention to endian conversions, page pin lifecycle, DMA direction currently hardcoded as `DMA_BIDIRECTIONAL`, and the SGL block-compaction logic in `genwqe_setup_sgl()`.

## `sources/bpf-next/drivers/misc/genwqe/genwqe_driver.h`
- Purpose: small public driver header for versioning, DDCB request allocation API, CRC32 declaration, and a debug hexdump helper.
- Important symbols/configuration: `DRV_VERSION`, `GENWQE_MAX_MINOR`, prototypes for `ddcb_requ_alloc()`, `ddcb_requ_free()`, `genwqe_crc32()`, and inline `genwqe_hexdump()`.
- Dependencies/integration: included by other GenWQE internals and likely by `card_base.h` users. It bridges allocation helpers implemented in `card_ddcb.c` and CRC in `card_utils.c`.
- Risks/study notes: low risk by itself; version string propagates into debug data and sysfs/debugfs output, so it is part of observable driver identity.

## `sources/bpf-next/drivers/misc/hi6421v600-irq.c`
- Purpose: cascaded IRQ controller driver for the Hi6421v600 PMIC, translating two PMIC IRQ status/mask banks into Linux virqs.
- Important symbols/configuration: `enum hi6421v600_irq_list` defines 14 hwirqs; `hi6421v600_irq_handler()` reads/acks bank registers and dispatches child IRQs, with special ordering for simultaneous `POWERKEY_DOWN` and `POWERKEY_UP`; `hi6421v600_irq_mask/unmask()` update PMIC mask registers under spinlock; `irq_domain_create_simple()` maps hwirqs.
- Dependencies/integration: depends on a parent PMIC `regmap` published by the core device, Linux IRQ domain/chip infrastructure, and a parent platform IRQ retrieved from the PMIC platform device.
- Risks/study notes: handler ignores `regmap_read()`/`write()` return codes, so bus failures are silent; the power-key special case is the notable behavioral detail because ordering matters to input consumers.

## `sources/bpf-next/drivers/misc/hisi_hikey_usb.c`
- Purpose: platform glue for HiKey USB topology, switching between onboard hub and Type-C/OTG paths while coordinating VBUS power and USB role-switch state.
- Important symbols/configuration: GPIO/regulator helpers `hub_power_ctrl()`, `usb_switch_ctrl()`, `usb_typec_power_ctrl()`; workqueue callback `relay_set_role_switch()` serializes hardware changes before calling downstream `usb_role_switch_set_role()`; `hisi_hikey_usb_of_role_switch()` discovers GPIOs and role switches from firmware properties.
- Dependencies/integration: depends on generic GPIO, regulator, device-property, and `usb_role_switch` frameworks. It registers its own hub-side role switch and relays role changes to another role switch representing the device side.
- Risks/study notes: state changes are deferred to a work item, so remove/shutdown paths should be checked with pending work in mind; the optional `reset` GPIO is fetched but not otherwise used in visible code.

## `sources/bpf-next/drivers/misc/hmc6352.c`
- Purpose: minimal I2C/sysfs driver for the Honeywell HMC6352 compass, exposing heading reads and simple calibration/power-mode commands.
- Important symbols/configuration: `compass_command()` sends one-byte device commands; `compass_store()` maps numeric sysfs input to command characters with `array_index_nospec()` hardening; `compass_heading_data_show()` issues `'A'`, sleeps 10 ms, then reads two bytes and formats tenths-of-degrees.
- Dependencies/integration: standard I2C client driver with a custom sysfs group `hmc6352/{heading0_input,calibration,power_state}`.
- Risks/study notes: global `compass_mutex` serializes all clients, not per-device; write sysfs API uses index values rather than human-readable strings; read path only checks negative `i2c_master_recv()` return, not short reads.

## `sources/bpf-next/drivers/misc/hpilo.c`
- Purpose: PCI character driver for HP iLO management channels, implementing shared-memory FIFO/descriptor queues, IRQ-driven receive wakeups, and per-channel device files.
- Important symbols/configuration: FIFO helpers (`fifo_enqueue/dequeue`, entry encoding macros from `hpilo.h`), CCB lifecycle (`ilo_ccb_setup/open/verify/close`), file operations (`ilo_read`, `ilo_write`, `ilo_poll`, `ilo_open`, `ilo_close`), and PCI bring-up (`ilo_probe`, BAR mapping, IRQ registration, `cdev` creation).
- Dependencies/integration: tightly coupled to `hpilo.h` layout definitions and device MMIO/shared-memory semantics. It uses Linux PCI, DMA coherent memory, cdev/class infrastructure, and a shared IRQ with device-specific doorbell registers.
- Risks/study notes: concurrency is complex and lock ordering is documented in `hpilo.h`; reset handling marks channels dead and requires userspace reopen; error handling is intentionally nonstandard around `pci_disable_device()` because another function shares the interrupt pin.

## `sources/bpf-next/drivers/misc/hpilo.h`
- Purpose: hardware/driver contract for HP iLO queues, channel control blocks, doorbells, FIFO entry encoding, and per-device/per-fd state.
- Important symbols/configuration: `struct ilo_hwinfo`, `struct ccb`, `struct ccb_data`, `struct fifo`; queue sizing constants like `NR_QENTRY`, `L2_QENTRY_SZ`, `ONE_DB_SIZE`; FIFO entry field masks and helpers; documented lock ordering (`open_lock` -> `alloc_lock` -> `fifo_lock`).
- Dependencies/integration: consumed throughout `hpilo.c` to map descriptor memory, interpret queue entries, and coordinate opens/closes/IRQ handling.
- Risks/study notes: this is effectively an ABI header for the in-memory queue format. Any change to structure size/alignment or bitfield constants would break hardware interaction.

## `sources/bpf-next/drivers/misc/ibmasm/Makefile`
- Purpose: build manifest for the IBM ASM service processor driver.
- Important symbols/configuration: aggregates `module.o`, `ibmasmfs.o`, event/command/heartbeat/lowlevel/remote sources into `ibmasm.o`; conditionally adds `uart.o` when `CONFIG_SERIAL_8250` is enabled.
- Dependencies/integration: shows the module is multi-file and that UART support is optional, matching the `#if IS_ENABLED(CONFIG_SERIAL_8250)` guards in headers/code.
- Risks/study notes: useful as a map of subsystem boundaries; no logic beyond object composition.

## `sources/bpf-next/drivers/misc/ibmasm/command.c`
- Purpose: serialized command queue for IBM ASM dot commands sent to the service processor.
- Important symbols/configuration: `ibmasm_new_command()` allocates refcounted command objects and buffers; `ibmasm_exec_command()` sends immediately if idle or queues otherwise; `ibmasm_receive_command_response()` copies MMIO response into the current command, marks completion, wakes waiters, and advances the queue.
- Dependencies/integration: depends on `struct service_processor`, `ibmasm_send_i2o_message()` from `lowlevel.c`, and refcount helpers/macros in `ibmasm.h`. It is the transport-independent sequencing layer used by dot-command, heartbeat, and reverse-heartbeat code.
- Risks/study notes: freeing removes `queue_node`, so list state must be initialized correctly; completion state is shared between IRQ context and sleepers, guarded partly by `sp->lock` and waitqueues.

## `sources/bpf-next/drivers/misc/ibmasm/dot_command.c`
- Purpose: parser/dispatcher for incoming dot-command messages and constructors for specific outbound dot commands (driver VPD, OS state).
- Important symbols/configuration: `ibmasm_receive_message()` routes by `dot_command_header.type`; `ibmasm_send_driver_vpd()` builds command `4.3.5.10`; `ibmasm_send_os_state()` builds command `4.3.6`.
- Dependencies/integration: sits above `command.c` and below interrupt/I2O transport. The outbound helpers are called during driver init/exit in `module.c`.
- Risks/study notes: message parsing trusts `get_dot_command_size()` enough to cap to `message_size`; VPD command construction uses fixed offsets and string contents, so it is protocol-specific rather than generic.

## `sources/bpf-next/drivers/misc/ibmasm/dot_command.h`
- Purpose: wire-format definition and helpers for the service-processor “dot command” protocol.
- Important symbols/configuration: packed `struct dot_command_header`; message type constants (`sp_write`, `sp_command_response`, `sp_event`, `sp_heartbeat`, etc.); `get_dot_command_size()` and `get_dot_command_timeout()` infer total payload length and timeout class from command bytes.
- Dependencies/integration: used everywhere IBM ASM builds, parses, or times dot commands.
- Risks/study notes: timeout policy is encoded by magic command-number checks; because the header is packed, code assumes exact on-wire layout.

## `sources/bpf-next/drivers/misc/ibmasm/event.c`
- Purpose: circular-buffer event capture and reader coordination for service-processor events delivered via interrupts.
- Important symbols/configuration: `ibmasm_receive_event()` copies event payload into the next slot and increments a serial number; `ibmasm_get_next_event()` blocks until a newer serial is available or cancelled; reader registration tracks each consumer independently with `next_serial_number`.
- Dependencies/integration: fed by `ibmasm_receive_message()` in interrupt context and surfaced to userspace via `ibmasmfs` event files.
- Risks/study notes: readers can lose events if they lag, by design; `ibmasm_get_next_event()` starts scanning from `next_index` rather than from oldest slot, so understanding wrap behavior is important when auditing missed-event semantics.

## `sources/bpf-next/drivers/misc/ibmasm/heartbeat.c`
- Purpose: handle service-processor-to-OS heartbeat replies and suspend them after kernel panic so firmware can reboot the host.
- Important symbols/configuration: global `suspend_heartbeats`; panic notifier flips it in `panic_happened()`; `ibmasm_receive_heartbeat()` copies the incoming heartbeat message, changes type to `sp_write`, and re-executes it through the normal command path.
- Dependencies/integration: uses the same command infrastructure as normal dot commands; notifier registration happens in module init/exit.
- Risks/study notes: `suspend_heartbeats` is global across all devices, not per-processor; heartbeat command reuse assumes only one outstanding heartbeat command object per service processor.

## `sources/bpf-next/drivers/misc/ibmasm/i2o.h`
- Purpose: packed header/types and sizing helpers for the lower-level I2O transport envelope used around dot commands.
- Important symbols/configuration: `struct i2o_header`, `I2O_HEADER_TEMPLATE`, `I2O_MESSAGE_SIZE`, `I2O_COMMAND_SIZE`, `outgoing_message_size()`, `incoming_data_size()`.
- Dependencies/integration: `lowlevel.c` wraps/unwraps command buffers with this format before touching mailbox/MFA registers.
- Risks/study notes: `struct i2o_message` stores `void *data` in a packed struct, but transport code treats `&message->data` as payload bytes; this is deliberate for layout but worth tracing carefully.

## `sources/bpf-next/drivers/misc/ibmasm/ibmasm.h`
- Purpose: central internal header for IBM ASM driver state, shared constants, refcount helpers, and subsystem interfaces.
- Important symbols/configuration: driver identity macros, timeout constants, `struct command`, `struct event_buffer`, `struct event_reader`, `struct reverse_heartbeat`, `struct service_processor`, and inline `command_get/put()` using `sp->lock`.
- Dependencies/integration: included by almost every IBM ASM source. It defines the object model that command/event/heartbeat/remote/fs/module layers all share.
- Risks/study notes: lifetime is lock-coupled because `command_put()` takes the command’s owning spinlock; fields like `current_command`, `event_buffer`, and `heartbeat` are cross-context shared state.

## `sources/bpf-next/drivers/misc/ibmasm/ibmasmfs.c`
- Purpose: custom `ibmasmfs` pseudo-filesystem exposing per-service-processor command, event, reverse-heartbeat, and remote-video control files.
- Important symbols/configuration: filesystem registration via `fs_context`; `ibmasmfs_add_sp()` appends detected processors; file ops implement synchronous command execution (`command_file_*`), event wait/cancel (`event_file_*`), reverse heartbeat control, and remote display setting register access.
- Dependencies/integration: sits directly on top of `struct service_processor` and the command/event/reverse-heartbeat APIs. It also accesses MMIO remote-video registers via pointers from `remote.h`.
- Risks/study notes: the mounted view is populated from a global linked list of service processors; there is no obvious list removal in visible code, so teardown ordering matters. Remote settings writes use `simple_strtoul()` on arbitrary userspace strings and write directly to MMIO.

## `sources/bpf-next/drivers/misc/ibmasm/lowlevel.c`
- Purpose: lowest transport layer for IBM ASM, moving commands through inbound/outbound I2O mailboxes and dispatching IRQ payloads upward.
- Important symbols/configuration: `ibmasm_send_i2o_message()` acquires an inbound MFA, writes `i2o_header` plus dot-command payload via `memcpy_toio()`, and rings the mailbox; `ibmasm_interrupt_handler()` checks SP and mouse interrupts, pulls the outbound MFA, and hands payloads to `ibmasm_receive_message()`.
- Dependencies/integration: depends on mailbox/register helpers in `lowlevel.h`, I2O definitions in `i2o.h`, message dispatcher in `dot_command.c`, and remote input handling in `remote.c`.
- Risks/study notes: command size is capped to `I2O_COMMAND_SIZE`, so oversize commands are truncated rather than rejected beyond buffer checks; IRQ path mixes remote-input and protocol-message handling in one handler.

## `sources/bpf-next/drivers/misc/ibmasm/lowlevel.h`
- Purpose: hardware register definitions and inline MMIO helpers for the IBM ASM/Condor service processor.
- Important symbols/configuration: vendor/device IDs, mailbox ports, interrupt control/status masks, MFA accessors, and helpers to enable/disable SP/UART interrupts or translate MFAs into `struct i2o_message *`.
- Dependencies/integration: used by module bring-up, UART support, and low-level transport code.
- Risks/study notes: `get_mfa_outbound()` retries a fixed number of times reading the outbound queue port; all helpers are raw register manipulations with no higher-level error handling.

## `sources/bpf-next/drivers/misc/ibmasm/module.c`
- Purpose: top-level PCI driver/module lifecycle for IBM ASM service processors.
- Important symbols/configuration: `ibmasm_init_one()` performs PCI enable/request, `ioremap`, IRQ registration, remote input setup, driver-VPD send, OS-up send, filesystem registration hookup, and optional UART registration; `ibmasm_remove_one()` sends OS-down, shuts off heartbeats/interrupts, frees resources.
- Dependencies/integration: orchestrates every other IBM ASM source file and registers the PCI ID table for the RSA device.
- Risks/study notes: init ordering is meaningful because heartbeats and event buffer must exist before interrupts start delivering messages. `ibmasmfs_add_sp()` is called on probe, but visible remove path does not remove the SP from the global filesystem list.

## `sources/bpf-next/drivers/misc/ibmasm/r_heartbeat.c`
- Purpose: userspace-driven reverse heartbeat loop from OS to service processor.
- Important symbols/configuration: static packed `rhb_dot_cmd` is command `4.3.6`; `ibmasm_start_reverse_heartbeat()` repeatedly sends it, waits for response, sleeps up to `REVERSE_HEARTBEAT_TIMEOUT`, and aborts after three failures or interruption; `ibmasm_stop_reverse_heartbeat()` wakes the waiter.
- Dependencies/integration: invoked through `ibmasmfs` reverse-heartbeat files and reuses normal command execution/waiting.
- Risks/study notes: return contract is unusual: success path returns `1`, interruption returns `-EINTR`. The loop tolerates intermittent failures rather than failing immediately.

## `sources/bpf-next/drivers/misc/ibmasm/remote.c`
- Purpose: decode service-processor remote mouse/keyboard events and inject them into Linux input devices.
- Important symbols/configuration: large `xlate`/`xlate_high` tables map protocol keysyms to Linux keycodes; `ibmasm_handle_mouse_interrupt()` drains the hardware queue; `send_mouse_event()` and `send_keyboard_event()` emit input events; `ibmasm_init_remote_input_dev()` registers one absolute mouse and one keyboard device.
- Dependencies/integration: consumes queue/register macros from `remote.h` and is triggered from `lowlevel.c` interrupt handler when mouse interrupts are pending.
- Risks/study notes: queue corruption protection is minimal: if reader/writer indices are out of bounds, the reader is reset to zero. The code handles both mouse and keyboard packets despite the function name being “mouse interrupt”.

## `sources/bpf-next/drivers/misc/ibmasm/remote.h`
- Purpose: MMIO offsets, queue helpers, packet layouts, and keysym constants for IBM ASM remote console input/video control.
- Important symbols/configuration: queue register macros (`get_queue_reader/writer`, `advance_queue_reader()`), `struct remote_input`, display-setting register address macros, and a large set of protocol key symbol constants.
- Dependencies/integration: used by `remote.c` and `ibmasmfs.c` to interpret queue contents and access remote-video settings.
- Risks/study notes: this is another protocol/hardware contract header; queue size and packet layout must stay synchronized with firmware.

## `sources/bpf-next/drivers/misc/ibmasm/uart.c`
- Purpose: optional registration of an 8250-compatible UART exposed by the IBM ASM hardware.
- Important symbols/configuration: `ibmasm_register_uart()` probes ownership by reading `UART_SCR`, configures a `uart_8250_port` on `SCOUT_COM_B_BASE`, registers it, and enables UART interrupts; `ibmasm_unregister_uart()` disables interrupts and unregisters the port.
- Dependencies/integration: compiled only when `CONFIG_SERIAL_8250` is enabled, matching the Makefile and macros in `ibmasm.h`.
- Risks/study notes: UART ownership detection is hardware-specific and binary: scratch-register zero means the service processor owns it, so the OS leaves it alone.

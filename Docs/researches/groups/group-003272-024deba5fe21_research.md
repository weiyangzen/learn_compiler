## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_version.h`
Purpose: single-source version stamp for the QLogic iSCSI HBA driver subset shown here.

Important symbols/configuration: `QLA4XXX_DRIVER_VERSION` is hard-coded to `"5.04.00-k6"`. This is likely consumed by module info, logging, or support diagnostics elsewhere, but no consumers are visible in this prompt.

Dependencies/integration: standalone header with no includes; its integration role is build-time/version metadata propagation.

Risks/study notes: version is manual string data, so drift is possible if release packaging or module metadata is updated elsewhere without touching this header.

## `sources/bpf-next/drivers/scsi/qlogicfas.c`
Purpose: top-level Linux SCSI host driver wrapper for ISA QLogic FAS408 cards. It probes configured I/O/IRQ pairs, allocates `Scsi_Host`, wires in callbacks from `qlogicfas408.c`, and manages module lifecycle.

Important symbols/configuration: `INT_TYPE` is fixed to `2` for active-high/totempole interrupts unless changed at compile time; module parameters `iobase[]` and `irq[]` support up to `MAX_QLOGICFAS` cards; `qlogicfas_driver_template` binds `info`, `queuecommand`, EH handlers, and BIOS geometry helpers from the shared FAS408 implementation.

Dependencies: depends directly on `qlogicfas408.h` and exported functions from `qlogicfas408.c`; uses SCSI midlayer APIs such as `scsi_host_alloc`, `scsi_add_host`, `scsi_scan_host`, `scsi_remove_host`; uses legacy resource APIs `request_region()` and `request_irq()`.

Integration role: thin bus-specific front-end for the shared chip logic. It turns per-card module parameters into registered SCSI hosts and keeps a private linked list in `cards` for unload.

Risks: detection is parameter-driven rather than broad auto-probe, so misconfiguration simply stops discovery; `qlogicfas_exit()` iterates `cards` while each release frees the current host/private area, so the loop advances through `priv->next` stored in memory being torn down, which is fragile; logging string in `qinfo` hard-codes driver version `0.46`, independent of module metadata.

Study notes: read this after `qlogicfas408.h` to understand what the private host data contains, then `qlogicfas408.c` for actual command execution.

## `sources/bpf-next/drivers/scsi/qlogicfas408.c`
Purpose: shared low-level chip logic for QLogic FAS408-family adapters, implementing register programming, pseudo-DMA transfers, interrupt handling, queuecommand, and error recovery.

Important symbols/configuration: `qlcfg5`..`qlcfgc` derive hardware register values from macros in `qlogicfas408.h`; `ql_zap()` resets chip/SCSI bus state; `ql_pdma()` implements PIO pseudo-DMA; `ql_wai()` is a watchdog-based polled wait; `ql_icmd()` programs a command; `ql_pcmd()` handles phase sequencing and completion; `qlogicfas408_queuecommand_lck()` serializes to a single in-flight command via `priv->qlcmd`.

Dependencies: tightly coupled to `qlogicfas408.h` macros like `REG0`, `REG1`, `WATCHDOG`, and compile-time tuning flags; depends on SCSI core helpers for command/result encoding and SG walking; exports symbols so multiple wrappers such as ISA/PCMCIA front-ends can reuse the implementation.

Integration role: this is the real hardware engine behind `qlogicfas.c`. The top-level host template callbacks point here, and the interrupt handler completes commands via `scsi_done()`.

Risks: comments already note non-terminating waits/layering issues; many hardware waits are busy loops with minimal timeout structure; only one command can be active at a time, so concurrency/scalability is intentionally minimal; `qlogicfas408_detect()` uses repeated XOR reads against the same register and is very hardware-specific; `qlogicfas408_host_reset()` assumes `cmd` is valid even though the comment says PCMCIA may call it with `cmd == NULL`, which is a concrete interface hazard visible in this file.

Study notes: trace command flow in order `queuecommand -> ql_icmd -> IRQ -> ql_pcmd -> scsi_done`. The exported helpers `setup`, `detect`, `disable_ints`, and `get_chip_type` are the bus wrapper touchpoints.

## `sources/bpf-next/drivers/scsi/qlogicfas408.h`
Purpose: shared configuration header and ABI surface for FAS408-based drivers.

Important symbols/configuration: compile-time tuning knobs include `QL_TURBO_PDMA`, `QL_ENABLE_PARITY`, `QL_RESET_AT_START`, `XTALFREQ`, `SLOWCABLE`, `FASTSCSI`, `FASTCLK`, `SYNCXFRPD`, and `SYNCOFFST`; `struct qlogicfas408_priv` is the per-host private state; `REG0`/`REG1` are register-bank switching macros; `WATCHDOG` defines a 5,000,000-jiffy timeout unit comment says “microseconds” but code uses `jiffies`.

Dependencies: used by both `qlogicfas.c` and `qlogicfas408.c`; assumes Linux SCSI host `hostdata` layout via `get_priv_by_cmd()` and `get_priv_by_host()` macros.

Integration role: provides the shared private structure, helper declarations, and hardware tuning constants that shape runtime behavior.

Risks: macro-heavy hardware access obscures control flow and depends on local variables named `qbase` and `int_type`; comment/unit mismatch on `WATCHDOG` can mislead maintenance; fixed-size `qinfo[80]` invites truncation risk if strings grow.

Study notes: this file is the quickest map of what state the low-level driver carries and which behavior is compile-time policy rather than runtime negotiation.

## `sources/bpf-next/drivers/scsi/qlogicpti.c`
Purpose: full SBUS QLogic ISP host driver for PTI/QLGC/SUNW devices, including firmware download, mailbox protocol, DMA queue management, interrupt-driven completion, SCSI host registration, and Open Firmware platform probing.

Important symbols/configuration: `mbox_param[]` encodes per-mailbox command input/output arity; `qlogicpti_mbox_command()` is the core firmware RPC path; `qlogicpti_reset_hardware()` and `qlogicpti_load_firmware()` perform bring-up; request/response ring handling is in `load_cmd()`, `qlogicpti_queuecommand_lck()`, and `qlogicpti_intr_handler()`; `qpti_template` publishes the host template; OF match table supports `"ptisp"`, `"PTI,ptisp"`, `"QLGC,isp"`, `"SUNW,isp"`; firmware blob is `qlogic/isp1000.bin`.

Dependencies: depends heavily on register/queue definitions in `qlogicpti.h`, Linux DMA API, firmware loader, OF/platform bus APIs, SBUS I/O helpers, and SCSI midlayer queueing/error handling.

Integration role: complete bus driver, unlike `qlogicfas.c` which wraps shared low-level logic. It owns probe/remove, hardware init, queue memory allocation, mailbox programming, IRQ handling, and per-device target configuration.

Risks: many mailbox/hardware waits are polling loops that only log timeouts and often continue; firmware download/reset path is long and stateful, so partial failures matter; `load_cmd()` can build continuation entries across the ring and relies on queue space accounting being correct; `update_can_queue()` is explicitly a workaround and indicates queue accounting fragility; `qlogicpti_abort()` linear-searches `cmd_slots` and assumes the command is still present.

Study notes: read with `qlogicpti.h` open. The main lifecycle is `probe -> map regs/IRQ/queues -> load firmware -> reset/init queues -> scsi_add_host -> queuecommand -> interrupt completion`.

## `sources/bpf-next/drivers/scsi/qlogicpti.h`
Purpose: hardware/software contract header for the SBUS QLogic ISP driver: register map, mailbox opcodes, queue entry formats, status codes, driver-private state, and ring helpers.

Important symbols/configuration: register offsets like `SBUS_CTRL`, `MBOX0..5`, `HCCTRL`; queue sizing `QLOGICPTI_REQ_QUEUE_LEN`, `RES_QUEUE_LEN`, `QUEUE_ENTRY_LEN`; mailbox result/event constants; wire-format structs `Entry_header`, `Command_Entry`, `Continuation_Entry`, `Marker_Entry`, `Status_Entry`; driver state `struct qlogicpti` containing mapped registers, DMA rings, command slot table, firmware revision fields, target parameters, and PTI status register bits.

Dependencies: consumed directly by `qlogicpti.c`; also encodes ABI-like hardware layout details that must match firmware expectations and DMA descriptors exactly.

Integration role: defines the binary queue/mailbox structures that the C driver writes into coherent DMA memory and that firmware writes back.

Risks: endianness-sensitive struct layouts are handled with `#ifdef __BIG_ENDIAN`; any mismatch here would corrupt firmware communication. `cmd_slots` exists because 32-bit firmware handles cannot store host pointers on large-address systems, so ring index integrity is critical.

Study notes: this is the key file for understanding hardware protocol. The queue-depth comments explain why `host->can_queue` and `host->sg_tablesize` are dynamically linked in the implementation.

## `sources/bpf-next/drivers/scsi/raid_class.c`
Purpose: transport class implementation exposing generic RAID attributes (`level`, `resync`, `state`) via sysfs-style transport containers independent of the underlying RAID implementation.

Important symbols/configuration: `struct raid_internal` wraps `raid_template`, function table, and dynamic attribute arrays; `raid_match()` currently only matches SCSI devices whose `hostt` cookie matches `raid_function_template.cookie`; macro-generated attribute show functions call optional backend getters before reading cached `struct raid_data`.

Dependencies: depends on transport class / attribute container infrastructure and SCSI device classification helpers; uses `linux/raid_class.h` types not shown here.

Integration role: backend RAID drivers call `raid_class_attach()` to register a template and later `raid_class_release()` to detach it. Runtime device instances get `raid_data` attached in `raid_setup()` and component devices are torn down in `raid_remove()`.

Risks: noisy `dev_printk(KERN_ERR, ...)` messages in normal remove paths look like debug leftovers; the design assumes backend `get_*` callbacks refresh `raid_data` side effects on `dev->parent`, which is implicit and worth verifying in consumers; only SCSI subsystem matching is implemented.

Study notes: useful as infrastructure, not a RAID engine. The visible ABI surface is the set of exposed attribute names and string mappings for RAID states/levels.

## `sources/bpf-next/drivers/scsi/script_asm.pl`
Purpose: single-pass Perl assembler that translates NCR 53c7x0/53c8x0 SCSI SCRIPTS assembly into generated C headers (`script.h`, `scriptu.h`) containing instruction arrays and patch metadata.

Important symbols/configuration: command-line `-s` options influence globals like `$prefix` and `$ncr7x0_family`; `%scsi_phases`, `%operators`, `%registers` define syntax and encoding tables; `patch()`, `parse_value()`, and `parse_conditional()` implement relocation and instruction-field encoding; main loop parses labels, `ABSOLUTE`, `RELATIVE`, `EXTERNAL`, `ENTRY`, `MOVE`, `SELECT`, `WAIT`, `SET/CLEAR`, `JUMP/CALL/INT`, `RETURN/INTFLY`, `DISCONNECT`, `NOP`.

Dependencies: pure Perl plus input assembly syntax; output is C source/header data intended for other SCSI drivers that embed NCR script microcode.

Integration role: build-time code generator for binary tooling/firmware-like script blobs. It also emits `LABELPATCHES` and `EXTERNAL_PATCHES` arrays for runtime relocation/patching.

Risks: pervasive global mutable state and `eval` on parsed values make the parser permissive but brittle; diagnostics are line-oriented and syntax-dependent; only a subset of NCR assembler features is implemented, explicitly excluding some constructs; output format is ABI-relevant for any runtime loader expecting these arrays.

Study notes: this is effectively a domain-specific assembler plus relocation packer. Focus on the generated-array contract near the end, not just parsing.

## `sources/bpf-next/drivers/scsi/scsi.c`
Purpose: core SCSI midlayer implementation for command completion, queue-depth management, VPD fetching/caching, REPORT SUPPORTED OPERATION CODES probing, CDL detection/enabling, device reference management, device iteration, and subsystem init/exit.

Important symbols/configuration: global `scsi_logging_level` with optional logging helpers; `scsi_finish_command()` is a key completion path that unblocks device/target/host and forwards to upper drivers plus `scsi_io_completion()`; queue management uses `scsi_device_max_queue_depth()`, `scsi_change_queue_depth()`, `scsi_track_queue_full()`; VPD path is `scsi_vpd_inquiry() -> scsi_get_vpd_size() -> scsi_get_vpd_page()/scsi_attach_vpd()`; command capability probing uses `scsi_report_opcode()` and `scsi_cdl_check()`.

Dependencies: central consumer of many SCSI core/private headers and helper functions defined elsewhere (`scsi_execute_cmd`, `scsi_mode_sense`, `scsi_io_completion`, `scsi_*_init_*`, tracing, sysfs, netlink).

Integration role: this is shared midlayer infrastructure every LLDD and upper SCSI driver relies on. It exports numerous symbols to drivers and initializes the subsystem with `subsys_initcall(init_scsi)`.

Risks: VPD and RSOC support paths are defensive because devices misreport sizes or choke on queries; queue-depth changes rely on `budget_map` presence and memory ordering (`wmb()`); CDL enablement changes device mode pages and has ATA-specific behavior, so it is more stateful than a pure capability probe.

Study notes: for this subset, prioritize `scsi_finish_command()`, queue-depth logic, VPD caching, and lookup/reference helpers because low-level drivers in this group feed into those APIs.

## `sources/bpf-next/drivers/scsi/scsi_bsg.c`
Purpose: SCSI BSG passthrough implementation for both classic `sg_io_v4` ioctl-style submission and modern `io_uring` command submission.

Important symbols/configuration: `struct scsi_bsg_uring_cmd_pdu` stores per-command state in `io_uring_cmd.pdu`; `scsi_bsg_uring_task_cb()` performs deferred unmap/copy-to-user/completion packaging; `scsi_bsg_uring_cmd_done()` schedules task work after request completion; `scsi_bsg_map_user_buffer()` maps either fixed or normal user buffers; `scsi_bsg_sg_io_fn()` is the synchronous path; `scsi_bsg_register_queue()` registers both handlers with `bsg_register_queue()`.

Dependencies: depends on block layer request allocation/execution, io_uring command APIs, SCSI command validation (`scsi_cmd_allowed()`), and the BSG UAPI layout (`bsg_scsi_res2_build`, `struct bsg_uring_cmd`, `struct sg_io_v4`).

Integration role: bridges userspace passthrough interfaces to `scsi_alloc_request()` and normal SCSI execution. It is queue-scoped, registered per `scsi_device`.

Risks: bidi commands are explicitly unsupported and warn once; user memory copy/mapping failures are late error paths that must free/unmap correctly; sense delivery differs between sync and io_uring paths but both depend on `CHECK CONDITION`; security-sensitive gate is `scsi_cmd_allowed()`.

Study notes: the io_uring path is structured around task_work because request teardown and user copies happen after end_io. That deferred ownership model is the key implementation detail.

## `sources/bpf-next/drivers/scsi/scsi_common.c`
Purpose: common initiator/target helpers for SCSI command sizes, device-type strings, persistent reservation type mapping, LUN packing/unpacking, and sense-buffer normalization/building/editing.

Important symbols/configuration: `scsi_command_size_tbl` is exported and ABI-relevant; `scsi_device_type()` exposes fixed-width strings also noted as `/proc/scsi/scsi` ABI; PR mapping helpers translate between SCSI and block enums; `scsilun_to_int()` and `int_to_scsilun()` encode/decode 8-byte LUNs; sense helpers include `scsi_normalize_sense()`, `scsi_sense_desc_find()`, `scsi_build_sense_buffer()`, `scsi_set_sense_information()`, and `scsi_set_sense_field_pointer()`.

Dependencies: uses only generic kernel helpers plus `scsi/scsi_common.h` and `uapi/linux/pr.h`; widely reusable by both core and drivers.

Integration role: low-level utility layer beneath the midlayer and target code. Several functions are exported GPL or non-GPL for broad kernel reuse.

Risks: device-type strings are part of userspace ABI and must remain stable; sense-buffer mutators must respect descriptor vs fixed format length rules, and buffer-size checks are the main safety mechanism.

Study notes: this file is mostly pure transformations. The most operationally important pieces are the sense helpers because many higher layers rely on normalized sense parsing.

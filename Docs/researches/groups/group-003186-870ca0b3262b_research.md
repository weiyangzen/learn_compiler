## `sources/bpf-next/drivers/scsi/bfa/bfa_ioc.h`
- Purpose: central IOC/adapter header for the BFA driver. It defines timer, DMA/KVA memory bookkeeping, mailbox plumbing, IOC/IOCPF state-machine types, hardware-interface vtable, and per-feature module state for SFP, flash, diag, PHY, FRU, ASIC-block config, and driver config.
- Important symbols/configuration: `struct bfa_ioc_s` is the core runtime object; `struct bfa_ioc_hwif_s` abstracts ASIC-generation-specific behavior; `enum ioc_event` and `enum iocpf_event` drive IOC state machines; `struct bfa_ioc_regs_s` names mapped MMIO registers; `BFA_TIMER_FREQ`, `BFA_DMA_ALIGN_SZ`, `BFI_SMEM_*`, `BFA_IOC_FW_SMEM_SIZE()`, and flash chunk macros are low-level configuration points.
- Dependencies: pulls in `bfad_drv.h`, `bfa_cs.h`, and `bfi.h`; relies on Linux kernel types/APIs like `list_head`, `readl/writel`, endianness helpers, `__iomem`, and firmware message/layout types from `bfi*`.
- Integration role: this header is the contract between common IOC logic, ASIC-specific implementations (`bfa_ioc_cb.c`, `bfa_ioc_ct.c`), higher-level modules (`bfa_port`, flash/SFP/diag/etc.), and embedded firmware image accessors (`bfi_image_*` externs).
- ABI/binary-tooling relevance: `#pragma pack(1)` around `struct bfa_dconf_*` makes that layout storage/flash-facing; `bfa_dma_be_addr_set()` and `__bfa_alen_set()` encode DMA addresses into firmware-visible big-endian structures; the firmware image globals and chunk getters expose built-in binary images.
- Risks: heavy cross-module coupling in one header; many async modules use ad hoc `busy`/`lock`/callback fields that are easy to desynchronize on IOC failure; endian-sensitive SG/DMA helpers are correctness-critical; state-machine/event enums are shared protocol surface.
- Study notes: track `notify_q` registration, `ioc_hwif` dispatch, and `*_meminfo`/`*_memclaim` patterns first; most higher modules follow the same mailbox + DMA-buffer + IOC-notify template declared here.

## `sources/bpf-next/drivers/scsi/bfa/bfa_ioc_cb.c`
- Purpose: Crossbow (`CB`) ASIC-specific IOC backend. It fills `struct bfa_ioc_hwif_s` with Crossbow implementations for register mapping, firmware compatibility checks, failure synchronization, and PLL init.
- Important symbols/configuration: `bfa_ioc_set_cb_hwif()` installs the backend; `bfa_ioc_cb_firmware_lock()` accepts shared firmware only if versions match or the alternate IOC is disabled; `bfa_ioc_cb_reg_init()` programs register pointers for a 2-function device; sync state is encoded with `BFA_IOC_CB_JOIN_MASK`/`BFA_IOC_CB_FWSTATE_MASK`.
- Dependencies: uses common IOC helpers from `bfa_ioc.h`, register constants from `bfi_reg.h`, and trace macros via `BFA_TRC_FILE`.
- Integration role: this is selected by common IOC attach/init logic for Crossbow adapters, after which all generic IOC operations call through `ioc->ioc_hwif`.
- Hardware behavior: `bfa_ioc_cb_notify_fail()` signals firmware/hardware failure via `err_set`; `bfa_ioc_cb_sync_*()` coordinates dual-function failure handling by manipulating join bits in the IOC state registers; `bfa_ioc_cb_pll_init()` fully resets interrupt state and both PLL control paths.
- Risks: `ioc_firmware_unlock()` and `ioc_isr_mode_set()` are no-ops, so any required cleanup/mode toggling must be handled elsewhere; sync correctness depends on shared MMIO state and exact sequencing; register tables assume only two PCI functions.
- Study notes: compare this file against `bfa_ioc_ct.c` to see how the common `ioc_hwif` contract varies by ASIC generation; the CB path uses simpler join-bit synchronization than CT/CT2.

## `sources/bpf-next/drivers/scsi/bfa/bfa_ioc_ct.c`
- Purpose: Catapult (`CT`) and Catapult-2 (`CT2`) ASIC-specific IOC backend. It provides firmware reference counting, register mapping for wider function layouts, failure synchronization, interrupt-mode setup, and generation-specific PLL/clock/NFC bring-up.
- Important symbols/configuration: `bfa_ioc_set_ct_hwif()` and `bfa_ioc_set_ct2_hwif()` install separate backends; `bfa_ioc_ct_firmware_lock()` uses `ioc_usage_sem_reg` and `ioc_usage_reg` as a shared firmware-use refcount; `ioc_fail_sync` encodes “sync required” and “sync acknowledged” bitmaps via `BFA_IOC_SYNC_REQD_SH`.
- Dependencies: same common IOC contract as `bfa_ioc_cb.c`, plus extensive `bfi_reg.h` register definitions for CT/CT2 PLL, NFC, mailbox, and personality registers.
- Integration role: this file is the hardware-specific half of common IOC lifecycle code for newer ASICs, including CNA/FCoE-aware failure signaling (`ll_halt` vs `err_set`) and port mapping based on personality registers rather than PCI function number.
- Hardware behavior: `bfa_ioc_ct_reg_init()` supports 4 PCI functions and two ports; `bfa_ioc_ct2_reg_init()` switches to CT2-specific register blocks and read-status handling; `bfa_ioc_ct2_poweron()` works around MSI-X vector-table setup when no ASIC block is present; `bfa_ioc_ct2_pll_init()` contains the most complex bring-up path, with NFC halt/resume/reset branches and BIOS ATC workaround.
- Risks: synchronization logic is denser than CB and easier to break; direct MMIO sequencing, polling loops, and magic register values are highly hardware-coupled; several branches depend on firmware/NFC state values and undocumented constants.
- Study notes: focus on three layers separately: firmware lock/refcount, fail-sync bitmap protocol, and PLL/NFC initialization. CT2 adds extra complexity around flash/NFC state and is the more failure-prone path to reason about.

## `sources/bpf-next/drivers/scsi/bfa/bfa_modules.h`
- Purpose: aggregate module-container definitions for the top-level `struct bfa_s`, plus attach/meminfo/iocdisable entry points for major FC modules.
- Important symbols/configuration: `struct bfa_modules_s` embeds all module instances; `struct bfa_s` is the root driver object and owns `ioc`, `iocfc`, `timer_mod`, completion queues, request-wait queues, MSI-X state, and the module aggregate; `BFA_CACHELINE_SZ` and trace enum constants are shared configuration.
- Dependencies: includes common core/service headers (`bfa_cs.h`, `bfa.h`, `bfa_svc.h`, `bfa_fcpim.h`, `bfa_port.h`) and therefore sits at a high aggregation layer.
- Integration role: this header defines object composition rather than behavior. It ties IOC, port, FCP, FCXP, remote-port, diagnostics, flash, PHY, FRU, and config modules into one driver instance used by attach/init code elsewhere.
- Risks: large embedded-object graph means initialization order matters; almost every module depends on `struct bfa_s` ownership and shared queues/IOC, so partial init or teardown bugs can cascade.
- Study notes: use this file as the map of “what lives inside `struct bfa_s`”; it is useful for locating module ownership and DMA/KVA segment macros declared in other headers.

## `sources/bpf-next/drivers/scsi/bfa/bfa_plog.h`
- Purpose: declares the per-port circular logging facility used for structured driver/FC event logging.
- Important symbols/configuration: `struct bfa_plog_rec_s` is the fixed-size log record; `struct bfa_plog_s` stores signature, enable flag, tick/head/tail, and 256 records; `enum bfa_plog_mid` and `enum bfa_plog_eid` define stable module/event IDs; `BFA_PL_LOG_REC_INCR()` manages ring advancement.
- Dependencies: includes `bfa_fc.h` and `bfa_defs.h`; logging APIs accept `struct fchs_s` and service enums visible in FC-facing code.
- Integration role: provides a stable binary/diagnostic record format that other modules can emit through `bfa_plog_str()`, `bfa_plog_intarr()`, and FC-header logging helpers.
- ABI/binary-tooling relevance: fixed field sizes, the `BFA_PL_SIG_STR` signature, and stable enum append-only guidance imply external tooling or userland decoders consume this buffer format.
- Risks: append-only enum comments indicate versioning sensitivity; string/int union layout and fixed field lengths constrain extensibility; consumers must interpret `log_type` and `log_num_ints` correctly.
- Study notes: this is a diagnostics surface, not control-path logic. The enum comments are important because they show the intended compatibility contract with external trace utilities.

## `sources/bpf-next/drivers/scsi/bfa/bfa_port.c`
- Purpose: implements the port module and the CEE submodule visible in `bfa_port.h`. Both are asynchronous mailbox-driven wrappers around firmware operations, with IOC-failure cleanup.
- Important symbols/configuration: `bfa_port_isr()` dispatches firmware replies for enable/disable and stats operations; `bfa_port_enable()/disable()/get_stats()/clear_stats()` build mailbox requests and enforce state guards; `bfa_port_stats_swap()` fixes firmware byte order/layout in `union bfa_port_stats_u`; `bfa_cee_*` functions mirror the same pattern for CEE attribute/stat retrieval and reset.
- Dependencies: depends on `bfa_ioc` mailbox/notify APIs, firmware message layouts from `bfi.h`, service definitions from `bfa_defs_svc.h`, and kernel time helpers (`ktime_get_seconds()`).
- Integration role: the port and CEE modules register mailbox ISRs with `bfa_ioc_mbox_regisr()` and IOC-event notifiers onto `ioc->notify_q`, making them consumers of the generic IOC transport/lifecycle declared in `bfa_ioc.h`.
- Behavior details: port operations refuse work when IOC is disabled/failing, when PBC or D-port mode blocks state changes, or when a previous request is pending; stats requests use preclaimed DMA memory and stamp `secs_reset` from host time after firmware data is copied in; IOC disable/failure paths proactively fail callbacks and clear pending state.
- Risks: all operations are single-flight per module instance via boolean pending flags, so missed ISR or missed notify cleanup can stall the module; stats swapping is endian/layout-sensitive; `bfa_cee_get_stats_isr()` uses `cpu_to_be32()` while “swapping” host-visible stats, which is subtle and worth checking against the expected firmware layout.
- Study notes: this file is a clean example of the driver’s common async pattern: validate IOC state, fill mailbox, queue it, complete in mailbox ISR, and unwind on IOC notify events.

## `sources/bpf-next/drivers/scsi/bfa/bfa_port.h`
- Purpose: declares the public port and CEE module interfaces and their per-instance state objects.
- Important symbols/configuration: `struct bfa_port_s` tracks IOC pointer, mailbox commands, pending flags, callbacks, stats DMA buffer, IOC notifier, and policy flags (`pbc_disabled`, `dport_enabled`); `struct bfa_cee_s` parallels that structure for CEE config/stats/reset operations; `BFA_MEM_PORT_DMA()` and `BFA_MEM_CEE_DMA()` expose embedded DMA segment descriptors for higher-level memory setup.
- Dependencies: includes `bfa_defs_svc.h`, `bfa_ioc.h`, and `bfa_cs.h`, so it depends on common status types, IOC transport types, and DMA helpers.
- Integration role: this header is the boundary consumed by attach/init code and by higher-level driver services that request port stats, port enable/disable, or CEE data.
- Risks: state is mostly mutable booleans and callback pointers rather than a stricter state machine; callers must honor single-request-at-a-time semantics implied by `*_pending` flags.
- Study notes: read this header together with `bfa_port.c`; most fields map directly to one mailbox command path, which makes it easy to correlate request state, DMA buffers, and IOC notifications.

## `sources/bpf-next/drivers/scsi/bfa/bfi_reg.h`
- Purpose: ASIC register map for QLogic/Brocade BR-series adapters, covering host interrupt/status/mask registers, PLL control, semaphores, mailbox/LPU command channels, GPIO/PSS control, and Catapult-2 (`CT2_*`) specific register blocks.
- Important symbols: per-function interrupt/mask/page registers (`HOSTFN*`), PLL bitfield builders (`__APP_PLL_*`, `__APP_PLL_SCLK_*`), function personality bits (`FNC_PERS_REG` and `__F[0-3]_*`), queue/interrupt masks (`__HFN_INT_*`), and shared semaphore aliases reused as IOC heartbeat/state locations (`BFA_IOC*_STATE_REG`, `BFA_FW_USE_COUNT`).
- Integration/risk/study notes: pure hardware ABI header, so macro values and bit shifts are contract-critical; it mixes multiple ASIC generations in one namespace, including duplicate/near-duplicate macro names. One visible sharp edge is `__APP_PLL_LCLK_FBCNT(_v)` using `__APP_PLL_SCLK_FBCNT_SH`, which is likely intentional only if both shifts match, otherwise it is a latent register-programming bug.

## `sources/bpf-next/drivers/scsi/bnx2fc/57xx_hsi_bnx2fc.h`
- Purpose: host-side interface (HSI) schema for the Broadcom/QLogic 57xx FCoE offload engine: doorbells, work queue entries, completion entries, task contexts, hash-table entries, connection DB layout, and firmware request/response formats.
- Important symbols: endian-sensitive doorbell structs (`b577xx_doorbell*`), KWQE/KCQE payloads (`fcoe_kwqe_*`, `fcoe_kcqe`), task-context blocks (`fcoe_task_ctx_entry` and its subcontexts), queue elements (`fcoe_sqe`, `fcoe_cqe`, `fcoe_xfrqe`, `fcoe_confqe`), and hash/statistics records (`fcoe_hash_table_entry`, `fcoe_statistics_params`).
- Integration/risk/study notes: this header is the firmware ABI for `bnx2fc`; field order, widths, and endianness are critical. The code relies on comments like `$$KEEP_ENDIANNESS$$` rather than explicit packing/static size assertions, so any compiler/layout drift or accidental field edits would be high-risk.

## `sources/bpf-next/drivers/scsi/bnx2fc/Kconfig`
- Purpose: exposes the driver as `CONFIG_SCSI_BNX2X_FCOE`.
- Important configuration: tristate module, depends on `PCI`, `LIBFC`, and `LIBFCOE`, and selects networking/Broadcom plumbing (`NETDEVICES`, `ETHERNET`, `NET_VENDOR_BROADCOM`, `CNIC`).
- Integration/risk/study notes: build is gated on both SCSI FC libraries and the Broadcom CNIC stack, which matches the code’s direct use of libfc/libfcoe plus CNIC ULP callbacks.

## `sources/bpf-next/drivers/scsi/bnx2fc/Makefile`
- Purpose: builds `bnx2fc.o` when `CONFIG_SCSI_BNX2X_FCOE` is enabled.
- Important configuration: object list is split across protocol/control files: `bnx2fc_els.o`, `bnx2fc_fcoe.o`, `bnx2fc_hwi.o`, `bnx2fc_io.o`, `bnx2fc_tgt.o`, and `bnx2fc_debug.o`.
- Integration/risk/study notes: the visible subset is incomplete without `bnx2fc_io.c` and `bnx2fc_tgt.c`; headers here expose APIs consumed across those translation units.

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc.h`
- Purpose: main internal driver header defining constants, core objects (`bnx2fc_hba`, `bnx2fc_interface`, `bnx2fc_rport`, `bnx2fc_cmd`), queue sizing, DMA/task resources, and cross-file function prototypes.
- Important symbols/configuration: queue/task geometry (`BNX2FC_*_WQES_MAX`, `BNX2FC_TASKS_PER_PAGE`, payload/MTU limits), state/flag bits for adapters, sessions, and commands, firmware stats accumulation macro `BNX2FC_STATS`, and the central resource graphs linking HBA -> interface -> lport -> rport -> command/task/DMA rings.
- Integration/risk/study notes: this header ties together libfc/libfcoe, SCSI midlayer, CNIC, PCI DMA, and firmware HSI structs. Several flags are bit numbers for `set_bit/test_bit`, not masks; that convention must be preserved. `BNX2FC_STATS` uses `0xfffffff` as wraparound compensation, which is notable because the source counters are 32-bit fields.

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_constants.h`
- Purpose: protocol/firmware constants for the FCoE HSI: versioning, KWQE/KCQE opcodes, completion codes, timer units, task state enums, task types, connection type, and firmware error codes.
- Important symbols: HSI version (`FCOE_HSI_MAJOR_VERSION`, `FCOE_HSI_MINOR_VERSION`), firmware opcodes/status codes, task TX/RX state values consumed when initializing or decoding task contexts, and the large `FCOE_ERROR_CODE_*` catalog used by unsolicited error reporting.
- Integration/risk/study notes: this is the semantic companion to `57xx_hsi_bnx2fc.h`; if these enums drift from firmware, command submission and completion decoding break even if struct layout remains valid.

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_debug.c`
- Purpose: runtime logging helpers for IO-, target-, and HBA-scoped messages.
- Important symbols: `BNX2FC_IO_DBG`, `BNX2FC_TGT_DBG`, and `BNX2FC_HBA_DBG` gate logging on `bnx2fc_debug_level` and format via `shost_printk` when an FC host is available, otherwise `pr_info`.
- Integration/risk/study notes: logging is lightweight and context-aware, but it assumes partially initialized object graphs can be null and explicitly falls back. These helpers are widely used in the visible ELS/FCoE/HWI code for tracing recovery flows.

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_debug.h`
- Purpose: debug-level definitions and logging interfaces.
- Important symbols: bitmask levels (`LOG_IO`, `LOG_TGT`, `LOG_HBA`, `LOG_ELS`, `LOG_MISC`, `LOG_ALL`), fast macros for ELS/MISC logging, and `__printf`-annotated declarations for the typed debug helpers.
- Integration/risk/study notes: the macros emit raw `pr_info`, while the helper functions preserve SCSI host context. Log-level values are ABI-stable only inside the module but exposed via the `debug_logging` module parameter.

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_els.c`
- Purpose: ELS/midpath request handling for offloaded sessions, including RRQ/REC/SRR recovery, ADISC/LOGO/RLS transmission, and response completion plumbing back into libfc.
- Important symbols/dependencies: `bnx2fc_initiate_els()` allocates an ELS command, builds `bnx2fc_mp_req` plus FC header, initializes a firmware middle-path task, queues it onto the session SQ, and arms timeout handling; `bnx2fc_process_els_compl()` copies the firmware response header/payload back into the request object and dispatches the callback.
- Integration/risk/study notes: this file is the bridge between libfc exchanges and firmware offload. Recovery paths aggressively use `BUG_ON`, spinlock drop/reacquire patterns, and reference-count juggling. Study the REC/SRR callbacks carefully: they branch on firmware error context, ABTS state, and tape-specific sequence-recovery support.

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_fcoe.c`
- Purpose: top-level driver/module integration: transport registration, CNIC ULP lifecycle, FIP/FCoE RX/TX handling, lport/vport creation, sysfs/controller enablement, host statistics, netevent handling, and module init/exit.
- Important symbols/dependencies: global lists (`adapter_list`, `if_list`), module params (`debug_logging`, `devloss_tmo`, `max_luns`, `queue_depth`, `log_fka`), transport templates (`bnx2fc_transport`, `bnx2fc_transport_function`, `bnx2fc_libfc_fcn_templ`, `bnx2fc_cnic_cb`), per-CPU IO threads plus one shared L2 RX thread, and interface/HBA constructors/destructors.
- Integration role: this file connects libfc/libfcoe to CNIC-backed offload hardware and the SCSI midlayer. `bnx2fc_xmit()` decides whether a frame stays on the software FCoE path or is redirected into an offloaded session; `_bnx2fc_create()` and CNIC start/stop manage controller lifetime.
- Risks/study notes: heavy concurrency and lifecycle coupling across RTNL, `bnx2fc_dev_lock`, per-HBA mutex/spinlocks, kthreads, workqueues, and wait queues. Visible sharp edges include blocking waits in link-down/destroy paths and `bnx2fc_tm_timeout_store()` returning `strlen(buf)` instead of `count`, which is unusual for sysfs writes.

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_hwi.c`
- Purpose: firmware-facing hardware interface: KWQE construction for init/stat/offload/enable/disable/destroy, KCQE dispatch, CQ/RQ processing, unsolicited completion handling, task-context initialization, doorbell mapping/ringing, and DMA resource allocation for task/hash/stat buffers.
- Important symbols/dependencies: session control senders (`bnx2fc_send_fw_fcoe_init_msg`, `bnx2fc_send_session_*`), KCQE dispatcher `bnx2fc_indicate_kcqe()`, fastpath/CQ handlers (`bnx2fc_process_new_cqes`, `bnx2fc_process_cq_compl`, `bnx2fc_process_unsol_compl`), task builders (`bnx2fc_init_task`, `bnx2fc_init_mp_task`, cleanup variants), and resource setup/teardown (`bnx2fc_setup_task_ctx`, `bnx2fc_setup_fw_resc`).
- Integration role: this is the driver’s firmware ABI executor. It turns the internal objects from `bnx2fc.h` into doorbells, DMA tables, and KWQEs, and converts firmware CQ/KCQ events back into driver work or libfc-visible frames.
- Risks/study notes: the code is dense with endian conversions, ring-index arithmetic, and context-ID based MMIO mapping. Notable sharp edges include mixed direct processing vs per-CPU deferred work, contiguous-RQ assumptions in `bnx2fc_get_next_rqe()`, and at least one suspicious conversion in unsolicited warning handling (`cpu_to_be16(err_entry->fc_hdr.ox_id)` used as a read-side decode).

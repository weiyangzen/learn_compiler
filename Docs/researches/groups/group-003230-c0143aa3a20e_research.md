## `sources/bpf-next/drivers/scsi/lpfc/lpfc_sli.h`
- Purpose: core LPFC transport header for both SLI-3 and SLI-4; it defines the driver’s main command, mailbox, ring, and I/O-buffer state containers.
- Important symbols/config: `struct lpfc_iocbq` is the central per-I/O object with WQE/IOCB storage, callback hooks, context union, and many `cmd_flag` bits (`LPFC_IO_FCP`, `LPFC_IO_NVME`, `LPFC_IO_VMID`, timeout/abort flags). `LPFC_MBOXQ_t` wraps mailbox commands plus saved caller context. `struct lpfc_sli_ring`, `struct lpfc_sli`, and `struct lpfc_io_buf` model ring state, global SLI state, and DMA-backed command buffers.
- Dependencies: heavily tied to kernel list/lock/timer/waitqueue types and to LPFC-specific hardware/types from other headers (`IOCB_t`, `MAILBOX_t`, `lpfc_wqe128`, `lpfc_queue`, NVMe/FC/SCSI objects).
- Integration role: this is the shared ABI between submission/completion paths, mailbox management, timeout/abort logic, and upper-layer SCSI/NVMe plumbing.
- Risks: structure reuse is extremely dense, with many unions and callback/context overloads; SLI-3 and SLI-4 layouts coexist in the same objects; correctness depends on flag discipline and lifetime/locking around `context_un`, `rsp_iocb`, `io_buf`, and queue membership lists.
- Study notes: trace `iotag`/`sli4_xritag` allocation, how `lpfc_io_buf.cur_iocbq` embeds the active IOCB, and which `cmd_flag` combinations are legal for FCP, NVMe, mailbox, and VMID-tagged I/O.

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_sli4.h`
- Purpose: SLI-4-specific LPFC header covering queue topology, HBA register mappings, resource pools, FCF discovery state, and exported SLI-4 operations.
- Important symbols/config: `struct lpfc_queue` models EQ/CQ/WQ/MQ/RQ instances, queue geometry, MMIO doorbells, work items, and stats; `struct lpfc_sli4_hdw_queue` groups per-hardware-queue I/O resources; `struct lpfc_sli4_hba` is the top-level SLI-4 device state with register windows, queues, resource bitmaps/lists, affinity info, and function pointers for doorbell operations. Queue sizing defaults and thresholds (`LPFC_*_DEF_COUNT`, poll limits, notify intervals) are all here.
- Dependencies: Linux IRQ polling, cpufreq, workqueues, timers, cpumasks, MMIO register access, plus many LPFC hardware/register types from other headers.
- Integration role: this header is the concrete SLI-4 contract used by queue setup/teardown, interrupt handling, FCF management, XRI/RPI allocation, and fast-path FCP/NVMe I/O.
- Risks: large mutable shared state across IRQ, poll, worker, and timer contexts; IF-type-specific register layouts are selected indirectly through function pointers and unions; queue/resource bookkeeping spans lists, counters, and bitmaps, so drift between them is a likely failure mode.
- Study notes: start with `enum lpfc_sli4_queue_type/subtype`, then map `lpfc_sli4_queue_setup()`/`*_create()` prototypes onto the fields in `lpfc_sli4_hba`. The inline helpers `lpfc_sli4_qe()` and `lpfc_sli4_unrecoverable_port()` are small but important for queue entry addressing and failure detection.

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_version.h`
- Purpose: version/identity constants for the LPFC driver module and interrupt handler naming.
- Important symbols/config: `LPFC_DRIVER_VERSION` is `"15.0.0.0"`, `LPFC_DRIVER_NAME` is `"lpfc"`, and handler name prefixes distinguish legacy SLI2/3 (`lpfc:sp`, `lpfc:fp`) from SLI4 (`lpfc:`).
- Dependencies: none beyond preprocessor composition.
- Integration role: feeds module description strings, log/reporting identity, and IRQ handler naming.
- Risks: purely declarative, but version strings can drift from behavior or downstream packaging expectations.
- Study notes: useful as an anchor when correlating logs, module metadata, and firmware compatibility text elsewhere.

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_vmid.c`
- Purpose: manages VMID lookup/allocation and registration kickoff for tagged I/O on LPFC vports.
- Important symbols/config: `lpfc_get_vmid_from_hashtable()` and `lpfc_put_vmid_in_hashtable()` wrap the UUID hash table; `lpfc_vmid_hash_fn()` computes the bucket key; `lpfc_vmid_get_appid()` is the main lookup/create path; `lpfc_reinit_vmid()` clears runtime VMID state after relogin. `lpfc_vmid_update_entry()` sets `app_id` or `cs_ctl_vmid`, updates read/write counters, and stamps per-CPU last-I/O time.
- Dependencies: Linux hash table macros, percpu allocation, DMA direction enum, LPFC vport/HBA state and external helpers such as `lpfc_vmid_uvem()`, `lpfc_vmid_cmd()`, `lpfc_vmid_get_cs_ctl()`.
- Integration role: called on I/O submission to resolve a host UUID into the wire-visible VMID tag and to trigger registration if the VMID is new.
- Risks: lock choreography is nontrivial because the code drops the read lock and retries under write lock; UUID length is taken from `strlen()` and copied without a visible bound check here; on the registration failure path, `free_percpu(vmp->last_io_time)` is called but the pointer is not cleared, which makes later slot reuse look dangerous.
- Study notes: follow the `LPFC_VMID_REGISTERED`, `LPFC_VMID_REQ_REGISTER`, and `LPFC_VMID_DE_REGISTER` flag transitions carefully, then trace how the inactivity timer is enabled once via `inactive_vmid_poll`.

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_vport.c`
- Purpose: implements LPFC NPIV virtual-port lifecycle: allocation, state updates, enable/disable, discovery synchronization, and deletion.
- Important symbols/config: `lpfc_vport_set_state()` mirrors FC transport state into LPFC internal `port_state`; `lpfc_alloc_vpi()` / `lpfc_free_vpi()` manage VPI bitmaps; `lpfc_vport_sparm()` fetches service parameters via mailbox; `lpfc_vport_create()`, `lpfc_vport_disable()`, and `lpfc_vport_delete()` are the main control entry points; `lpfc_create_vport_work_array()` snapshots active vports with host references.
- Dependencies: FC transport and SCSI host APIs, LPFC mailbox/discovery helpers, timers, debugfs/sysfs helpers, and many flags/state constants from other LPFC headers.
- Integration role: this is the bridge from the FC transport’s `fc_vport` operations into LPFC resource management, fabric login/logout, and SLI4 `INIT_VPI` handling.
- Risks: the code mixes synchronous waits, async mailbox completions, and discovery state polling; reference-counting in delete is subtle because `scsi_host_get/put()` must survive asynchronous `UNREG_VPI`; on the SLI4 `INIT_VPI` failure path in `lpfc_vport_create()`, cleanup is visibly incomplete in this file (`destroy_port()` is not called there).
- Study notes: trace the state machine around `FC_VPORT_NEEDS_INIT_VPI` and `FC_VPORT_NEEDS_REG_VPI`, and pay attention to the conditions that skip FDISC or LOGO when link topology, fabric support, or VPI registration state do not line up.

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_vport.h`
- Purpose: declares LPFC vport control/data structures and public entry points.
- Important symbols/config: `struct vport_info` exposes link type, state, failure reason, WWNs, and capacity counters; `struct vport_data` carries creation parameters; return codes are `VPORT_OK`, `VPORT_ERROR`, `VPORT_INVAL`, `VPORT_NOMEM`, `VPORT_NORESOURCES`; `DID_VPORT_ERROR` is the host-byte error for failed virtual links.
- Dependencies: `Scsi_Host`, LPFC HBA types, and FC vport state enums.
- Integration role: small control-plane header shared by vport management code and callers that need to create/delete/query virtual ports.
- Risks: these structs behave like an external control ABI; field semantics and return codes need to stay stable if other code or tooling consumes them.
- Study notes: compare `vport_info` failure/state fields against how `lpfc_vport_set_state()` maps transport states in `lpfc_vport.c`.

## `sources/bpf-next/drivers/scsi/mac53c94.c`
- Purpose: low-level SCSI host driver for the NCR/AMD 53C94 controller used on Power Macintosh external SCSI, paired with a DBDMA engine.
- Important symbols/config: `struct fsc_state` holds mapped registers, DMA engine, one-command-at-a-time request queue, and phase state; `mac53c94_queue_lck()` enqueues work; `mac53c94_start()` programs selection and DMA; `mac53c94_interrupt()` is a hand-written phase machine (`selecting`, `dataing`, `completing`, `busfreeing`); `set_dma_cmds()` builds DBDMA descriptors from the SG list.
- Dependencies: macio resource APIs, DBDMA/MMIO register blocks, SCSI core host template, and the hardware definitions in `mac53c94.h`.
- Integration role: standalone Macintosh SCSI adapter driver that owns command queuing, DMA programming, interrupt handling, and host registration.
- Risks: `do_mac53c94_interrupt()` dereferences `current_req->device->host` before checking whether a command is active, so a spurious IRQ looks unsafe; DMA descriptors are allocated with `kmalloc` and fed through `virt_to_phys()` despite the in-file FIXME about proper DMA-consistent allocation; only one outstanding command is supported, so latency/backpressure behavior is simplistic.
- Study notes: read the phase machine together with the register definitions in `mac53c94.h`; the driver expects selection completion, optional data phase, status/message fetch, then disconnect, with very little recovery beyond reset/error completion.

## `sources/bpf-next/drivers/scsi/mac53c94.h`
- Purpose: hardware register layout and bitfield definitions for the 53C94 controller, plus per-command private storage.
- Important symbols/config: `struct mac53c94_regs` models the sparse 16-byte register spacing; macros define command codes (`CMD_SELECT`, `CMD_XFER_DATA`, `CMD_SCSI_RESET`), status/interrupt bits, timeout and clock encodings, and phase/sequence constants. `struct mac53c94_cmd_priv` stores residual count and completion status/message bytes.
- Dependencies: SCSI command private storage via `scsi_cmd_priv()`.
- Integration role: hardware ABI consumed directly by `mac53c94.c` for MMIO access and interrupt/phase decoding.
- Risks: register alias macros (`dest_id`, `sel_timeout`, `sync_period`, `sync_offset`) depend on the chip’s alternate register semantics and make misuse easy if read/write context is wrong.
- Study notes: this file is best read alongside the interrupt handler because the handler’s decisions are mostly direct tests against `STAT_*`, `INTR_*`, and `SS_*` definitions from here.

## `sources/bpf-next/drivers/scsi/mac_esp.c`
- Purpose: Macintosh Quadra front-end for the generic ESP SCSI core, providing register access and pseudo-DMA/PIO transport.
- Important symbols/config: `struct mac_esp_priv` stores PDMA register pointers; `mac_esp_write8/read8()` handle Nubus-spaced registers; `MAC_ESP_PDMA_LOOP` is the 68k inline-asm transfer engine; `mac_esp_send_pdma_cmd()` drives PDMA transfers; `mac_scsi_esp_intr()` services up to two shared ESP instances on one edge-triggered IRQ; `esp_mac_probe()` selects hardware variant behavior based on `macintosh_config->scsi_type`.
- Dependencies: generic ESP layer (`esp_scsi.h`, `scsi_esp_register()`, `scsi_esp_intr()`), Macintosh VIA/Nubus/platform APIs, and 68k inline assembly support.
- Integration role: adapts platform-specific register spacing and PDMA signaling to the reusable ESP SCSI core.
- Risks: `mac_esp_ops` is a global struct, but probe mutates its `send_dma_cmd` function when a PIO-only controller is found, which can affect all instances rather than just one device; the shared-IRQ registration intentionally expects the second `request_irq()` to fail and falls back to a global dispatch table, which is fragile; the PDMA path relies on fault-table-backed asm and hardware polling loops.
- Study notes: focus on the three Quadra variants first: Quadra uses PDMA without `pdma_regs`, Quadra2 adds PDMA status regs, Quadra3 falls back to PIO and disables sync.

## `sources/bpf-next/drivers/scsi/mac_scsi.c`
- Purpose: Macintosh platform wrapper around the generic NCR5380 SCSI core, with pseudo-DMA helpers that tolerate bus faults on 68k hardware.
- Important symbols/config: the preprocessor block maps NCR5380 core hooks (`NCR5380_*`) onto local implementations; `MOVE_BYTE`, `MOVE_WORD`, and `MOVE_16_WORDS` are fault-recovering asm primitives; `macscsi_pread()` / `macscsi_pwrite()` implement pseudo-DMA in 512-byte chunks; module parameters tune queue depth, SG size, host ID, pseudo-DMA threshold, and Toshiba timing quirks.
- Dependencies: included generic core sources `NCR5380.h` and `NCR5380.c`, Macintosh platform detection/config, MMIO helpers, and platform resources.
- Integration role: platform-specific transport layer that reuses the generic NCR5380 state machine but supplies register access, DMA policy, and probing logic.
- Risks: correctness depends heavily on complex inline asm fixup behavior; pseudo-DMA residual/error semantics are subtle because negative/zero return values encode fault uncertainty; behavior varies materially by model (`MAC_MODEL_IIFX`) and module parameters.
- Study notes: understand `macscsi_dma_xfer_len()` and the host flags passed to `NCR5380_init()` before diving into the asm helpers; that explains when the core uses pseudo-DMA versus byte-at-a-time transfers.

## `sources/bpf-next/drivers/scsi/megaraid.c`
- Purpose: legacy LSI/AMI MegaRAID PCI SCSI driver, including PCI probe/remove, mailbox transport, SCB lifecycle, `/proc` reporting, and a character-device ioctl interface.
- Important symbols/config: module parameters `max_cmd_per_lun`, `max_sectors_per_io`, and `max_mbox_busy_wait`; mailbox/MMIO macros `RDINDOOR`/`WRINDOOR`; command flow centers on `mega_build_cmd()`, `issue_scb()`, `issue_scb_block()`, `mega_cmd_done()`, and SCB free/pending/completed lists; management/control paths include `megadev_ioctl()`, `mega_internal_command()`, and many firmware capability probes (`mega_query_adapter()`, `mega_support_ext_cdb()`, `mega_support_random_del()`).
- Dependencies: PCI, DMA, SCSI midlayer, procfs, character devices, and a large private type/macro surface from `megaraid.h`.
- Integration role: full-stack adapter driver that translates SCSI commands into firmware mailbox or passthrough commands, handles interrupts, and exposes out-of-band management via ioctls and `/proc`.
- Risks: many code paths truncate DMA addresses to `u32` unless special 64-bit command forms are used; there is extensive polling and busy-waiting around mailbox ownership; legacy ioctl compatibility (`mega_m_to_n()` / `mega_n_to_m()`) is complex and security-sensitive; logical-drive versus physical-drive routing depends on boot-drive remapping and controller capabilities, making address mapping easy to get wrong.
- Study notes: first map the SCB state machine (`FREE` -> pending -> issued -> completed/free), then read `mega_build_cmd()` carefully because it contains the core logical/physical routing rules, command synthesis, and SG setup policy.

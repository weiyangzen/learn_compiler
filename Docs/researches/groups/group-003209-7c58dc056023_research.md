## `sources/bpf-next/drivers/scsi/ibmvscsi/ibmvscsi.c`
- Purpose: IBM POWER virtual SCSI initiator/client driver. It exposes a `scsi_host_template`, exchanges 16-byte CRQ entries with the hypervisor, and sends SRP IUs via DMA to a hosting partition.
- Important symbols/config: module params `max_id`, `max_channel`, `init_timeout`, `max_requests`, `fast_fail`, `client_reserve`; core paths are `ibmvscsi_init_crq_queue()`, `initialize_event_pool()`, `ibmvscsi_queuecommand_lck()`, `ibmvscsi_send_srp_event()`, `ibmvscsi_handle_crq()`, and the login/MAD chain `send_mad_adapter_info()` -> `enable_fast_fail()`/`send_mad_capabilities()` -> `send_srp_login()`.
- Dependencies: Power hypervisor/VIO (`plpar_hcall_norets`, `vio_*`, `asm/vio.h`), Open Firmware properties, SCSI midlayer, SRP transport, and layout/types from `ibmvscsi.h` plus `scsi/viosrp.h`.
- Integration role: probe allocates a `Scsi_Host`, persistent DMA buffers, CRQ page, and event pool; then it registers an SRP rport, negotiates adapter info/capabilities/login, and finally scans the host once `request_limit` becomes valid. Runtime I/O maps SG lists into SRP direct/indirect descriptors and uses CRQ tags as completion correlation.
- Risks: concurrency is intricate across `host_lock`, tasklet context, timers, kthread recovery, and `request_limit` accounting; error paths frequently collapse to `-1`/`DID_ERROR`; large-transfer handling depends on indirect descriptor limits and AIX version quirks; correctness relies on explicit memory barriers (`mb/rmb/wmb`) around CRQ and DMA visibility.
- Study notes: follow the state flow from `ibmvscsi_probe()` to `ibmvscsi_do_work()` and then response handling in `handle_cmd_rsp()`; the driver reserves the last request slots for abort/reset semantics, which explains several “host busy” returns that are not simple queue exhaustion.

## `sources/bpf-next/drivers/scsi/ibmvscsi/ibmvscsi.h`
- Purpose: shared definitions for the initiator driver.
- Important symbols/config: queue sizing constants (`IBMVSCSI_MAX_REQUESTS_DEFAULT`, `IBMVSCSI_MAX_SECTORS_DEFAULT`, `IBMVSCSI_MAX_LUN`, `MAX_INDIRECT_BUFS`); transport containers `struct crq_queue`, `struct srp_event_struct`, `struct event_pool`; recovery enum `enum ibmvscsi_host_action`; per-adapter state in `struct ibmvscsi_host_data`.
- Dependencies: Linux completion/list/interrupt types and SRP/VIO protocol structs from `scsi/viosrp.h`.
- Integration role: the `.c` file stores all live CRQ, DMA, sent-list, timer, and MAD capability state in `ibmvscsi_host_data`; `srp_event_struct` is the central correlation object for both SCSI commands and internal MAD/login traffic.
- Risks/study notes: `atomic_t free` is the event-pool ownership guard, so pool misuse is a major failure mode; understanding `xfer_iu` versus inline `iu` is essential because requests are composed locally then copied into coherent transfer storage.

## `sources/bpf-next/drivers/scsi/ibmvscsi_tgt/Makefile`
- Purpose: build rules for the IBM virtual SCSI target driver.
- Important symbols/config: `obj-$(CONFIG_SCSI_IBMVSCSIS) += ibmvscsis.o`; composite object `ibmvscsis-y := libsrp.o ibmvscsi_tgt.o`.
- Dependencies/integration: the target module is split between protocol helpers in `libsrp.c` and the fabric/transport implementation in `ibmvscsi_tgt.c`.
- Study notes: this is a simple aggregation Makefile; there are no per-file flags or feature toggles here.

## `sources/bpf-next/drivers/scsi/ibmvscsi_tgt/ibmvscsi_tgt.c`
- Purpose: IBM virtual SCSI target/server driver. It accepts CRQ/SRP traffic from a client partition and bridges it into the Linux target core (`target_core_fabric` / LIO).
- Important symbols/config: globals `max_vdma_size`, `system_id`, `partition_name`, `partition_number`; the state machine revolves around `vscsi->state`/`vscsi->flags` and helpers such as `ibmvscsis_post_disconnect()`, `ibmvscsis_disconnect()`, `ibmvscsis_adapter_idle()`, `ibmvscsis_trans_event()`, `ibmvscsis_parse_command()`, `ibmvscsis_srp_cmd()`, `srp_build_response()`, and `ibmvscsis_rdma()`.
- Dependencies: VIO + PHYP hcalls (`h_reg_crq`, `h_free_crq`, `h_send_crq`, `h_copy_rdma`, `h_vioctl`), device tree, `scsi/viosrp.h`, target core fabric APIs, and SRP helper routines from `libsrp.c`.
- Integration role: module init registers a device class, a target fabric template, and a VIO driver; probe allocates CRQ memory, IU pools, timers, workqueue, IRQ/tasklet plumbing, and exposes a configfs fabric endpoint that later creates TPGs and sessions via `target_setup_session()`.
- Runtime flow: CRQ entries are consumed in tasklet context, payload IUs are pulled via remote DMA, MADs service handshake/capability paths, SRP login creates a TCM session, and SCSI/TMR work is queued to a worker that submits to LIO and later sends CRQ completions back.
- Risks: the disconnect/reconnect logic is highly stateful and explicitly works around lock-dropping races with `phyp_acr_state/phyp_acr_flags`; queue-full handling uses an hrtimer retry loop and can defer responses for long periods; RDMA error handling mixes transport recovery with command cleanup; correctness depends on a subtle split between interrupt-lock, workqueue, and tasklet contexts.
- Study notes: read this in layers: CRQ lifecycle, adapter state machine, MAD/login protocol, then target-core callbacks. The fabric ops near the end explain how the virtual adapter becomes a configfs-visible LIO fabric.

## `sources/bpf-next/drivers/scsi/ibmvscsi_tgt/ibmvscsi_tgt.h`
- Purpose: target-side protocol, state, and wrapper definitions.
- Important symbols/config: queue limits (`MAX_CMD_Q_PAGES`, `CRQ_PER_PAGE`, `MAX_H_COPY_RDMA`), transport enums (`srp_valid`, `srp_format`, `srp_trans_event` come from `libsrp.h`; this file adds state/flag bitmasks like `WAIT_CONNECTION`, `SRP_PROCESSING`, `ERR_DISCONNECT_RECONNECT`, `PROCESSING_MAD`, `RESPONSE_Q_DOWN`), command/session objects (`struct ibmvscsis_cmd`, `struct ibmvscsis_tport`, `struct scsi_info`), and hypervisor-call macros.
- Dependencies: `libsrp.h`, VIO/SRP protocol structs, target-core `se_cmd`/session types, hrtimer/workqueue primitives.
- Integration role: `struct scsi_info` is the target driver’s master object, bundling CRQ state, response timing, transport-core objects, device metadata, and the disconnect bookkeeping that the `.c` file mutates under `intr_lock`.
- Risks: state and policy are encoded mostly as bitfields/macros, so invalid combinations are easy to create; `TARGET_STOP()` and `PRESERVE_FLAG_FIELDS` are key to understanding why some paths stop consuming CRQ entries but preserve suspend-related flags; the hypercall wrapper macros hard-code ABI argument placement and are effectively part of the driver ABI surface.

## `sources/bpf-next/drivers/scsi/ibmvscsi_tgt/libsrp.c`
- Purpose: reusable SRP helper library for target-side IU allocation and SRP data descriptor handling.
- Important symbols/config: pool/ring allocators `srp_target_alloc()` / `srp_target_free()`, IU object queue `srp_iu_get()` / `srp_iu_put()`, and descriptor/data helpers `srp_transfer_data()`, `srp_data_length()`, `srp_get_desc_table()`.
- Dependencies: DMA coherent allocation, `kfifo`, scatterlist DMA mapping, `scsi/srp.h`, and target command layout from `ibmvscsi_tgt.h`.
- Integration role: `ibmvscsi_tgt.c` uses this file to provision per-request IU buffers and to walk direct/indirect SRP descriptors when moving data between the client’s remote memory and the target-core scatterlist.
- Risks: indirect descriptors can require an extra DMA-coherent fetch of the descriptor table; `srp_transfer_data()` assumes descriptor layout offsets derived from `add_cdb_len` and `buf_fmt`; failures during SG mapping or external indirect-table fetch abort the transfer path quickly.
- Study notes: `srp_direct_data()` and `srp_indirect_data()` are the core protocol decoders; `srp_get_desc_table()` is intentionally lightweight and only infers direction and total length, not full semantic validation.

## `sources/bpf-next/drivers/scsi/ibmvscsi_tgt/libsrp.h`
- Purpose: public declarations for the SRP helper layer used by the target driver.
- Important symbols/config: protocol enums for CRQ valid bits, formats, init messages, transport events, status codes, OS types, and task attributes; buffer/pool types `struct srp_buf`, `struct srp_queue`, `struct srp_target`, `struct iu_entry`; callback typedef `srp_rdma_t`.
- Dependencies: `linux/kfifo.h`, `scsi/srp.h`, and forward declaration of `struct ibmvscsis_cmd`.
- Integration role: this header provides the boundary between generic SRP buffer management and the IBM-specific target transport code.
- Risks/study notes: `srp_cmd_direction()` is a compact but asymmetric rule that treats any outbound descriptor nibble as write-to-target and otherwise read-from-target; consumers must already know whether “no descriptors” means `DMA_NONE` elsewhere.

## `sources/bpf-next/drivers/scsi/imm.c`
- Purpose: low-level SCSI host driver for the Iomega MatchMaker/ZIP Plus parallel-port adapter.
- Important symbols/config: module param `mode`; per-adapter `imm_struct`; transport primitives `imm_connect()`, `imm_select()`, `imm_wait()`, `imm_in()/imm_out()`, `imm_send_command()`, `imm_completion()`, `imm_engine()`; host template `imm_template`; parport attach/detach paths `__imm_attach()` / `imm_detach()`.
- Dependencies: parport subsystem, direct port I/O (`inb/outb` via `imm.h`), delayed work instead of hardware interrupts, and the SCSI midlayer.
- Integration role: each parport device becomes a `Scsi_Host`; commands are single-threaded (`can_queue = 1`) and progressed by a delayed-work polling loop because the hardware does not generate real interrupts.
- Risks: timing is polling-heavy with many `udelay()` loops and manual state transitions; mode negotiation/autodetect is hardware-fragile; scatter/gather handling pads odd byte counts for transport reasons; abort support is intentionally limited because the interface cannot signal SCSI messages properly.
- Study notes: `imm_engine()` is the driver’s real state machine; phases 0..8 represent parport claim, SCSI selection, command send, optional data phase, and final status/message fetch. `device_check()` doubles as mode probing and initial hardware validation.

## `sources/bpf-next/drivers/scsi/imm.h`
- Purpose: hardware constants, mode definitions, low-level I/O macros, and small helpers for `imm.c`.
- Important symbols/config: mode IDs (`IMM_AUTODETECT` through `IMM_EPP_32`), timing constants (`IMM_BURST_SIZE`, `IMM_SELECT_TMO`, `IMM_SPIN_TMO`), connect-mode constants, raw register access macros (`r_dtr`, `w_ctr`, etc.), and `imm_scsi_pointer()` for per-command private storage.
- Dependencies: parport-era kernel headers, direct x86 I/O accessors, and SCSI host definitions.
- Integration role: the C file depends on this header for all bus-level register operations and for translating `scsi_cmnd` private storage into `struct scsi_pointer`.
- Risks/study notes: nearly all hardware access is macro-based and side-effectful, so debugging requires following register writes carefully; `IMM_MODE_STRING` is the human-facing decode table used by proc output and probe logging.

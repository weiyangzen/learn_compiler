## `sources/bpf-next/drivers/scsi/isci/task.c`
- Purpose: libsas-facing task and task-management implementation for the Intel `isci` SAS driver. It submits normal I/O, builds/sends TMFs, handles abort/reset flows, and completes TMF requests coming back from SCI core.
- Important symbols: `isci_task_execute_task()`, `isci_task_execute_tmf()`, `isci_task_abort_task()`, `isci_task_lu_reset()`, `isci_task_I_T_nexus_reset()`, `isci_task_request_complete()`, and helper `isci_task_refuse()` for synchronous failure completion back into libsas.
- Dependencies: uses `sas_task`, `domain_device`, `libsas` TMF response codes, `isci_host` / `isci_remote_device` / `isci_request`, SCI core entry points like `sci_controller_start_task()` / `sci_controller_complete_io()`, and remote-device control helpers such as `isci_remote_device_suspend_terminate()` / `resume_from_abort()`.
- Integration role: this is the SAS Domain Template side of the driver. It maps libsas operations onto isci request/tag allocation, remote-device state checks (`IDEV_IO_READY`, `IDEV_GONE`, `IDEV_IO_NCQERROR`), and host/device reset machinery.
- Risks: lock ordering is delicate (`ihost->scic_lock`, `task->task_state_lock`); multiple error paths manually free tags; several TMF ops are stubbed to `TMF_RESP_FUNC_FAILED`; `gfp_flags` is unused; `lun` is accepted by reset helpers but not copied into the visible TMF payload here.
- Study notes: abort path intentionally skips sending TMF for SMP, SATA/STP, already-complete-in-target, or gone devices; `isci_task_request_complete()` copies protocol-specific TMF response data and wakes the waiting completion; failed execute paths often report `SAS_QUEUE_FULL` to force SCSI-layer retry rather than hard failure.

## `sources/bpf-next/drivers/scsi/isci/task.h`
- Purpose: public task/TMF interface for `isci`, plus the local TMF object definition shared with request-construction/completion code.
- Important symbols: `ISCI_TERMINATION_TIMEOUT_MSEC`, `enum isci_tmf_function_codes`, `struct isci_tmf`, and declarations for libsas entry points such as `isci_task_execute_task()`, `isci_task_abort_task()`, `isci_task_lu_reset()`, and `isci_task_request_complete()`.
- Dependencies: pulls in `<scsi/sas_ata.h>` and `host.h`; `struct isci_tmf` embeds protocol response storage as either `ssp_response_iu`, `dev_to_host_fis`, or raw SSP response bytes.
- Integration role: provides the ABI between task code and lower request code, especially for TMF construction helpers that need IO tag, protocol, completion pointer, and response buffer layout.
- Risks: header declares accessor helpers (`isci_task_ssp_request_get_*`) whose implementations are not shown here; `struct isci_tmf`’s response union must stay layout-compatible with request completion copy logic.
- Study notes: `isci_print_tmf()` is the main debug formatter and shows the SATA vs SSP split clearly; TMF function codes directly alias libsas `TMF_ABORT_TASK` and `TMF_LU_RESET`.

## `sources/bpf-next/drivers/scsi/isci/unsolicited_frame_control.c`
- Purpose: initialize and manage the unsolicited-frame buffer/header/address-table structures used by the SCU hardware.
- Important symbols: `sci_unsolicited_frame_control_construct()`, `sci_unsolicited_frame_control_get_header()`, `sci_unsolicited_frame_control_get_buffer()`, and `sci_unsolicited_frame_control_release_frame()`.
- Dependencies: relies on `isci_host` DMA allocations (`ufi_dma`, `ufi_buf`), constants like `SCU_MAX_UNSOLICITED_FRAMES` and `SCU_UNSOLICITED_FRAME_BUFFER_SIZE`, plus register macros such as `SCU_UFQGP_GEN_BIT()`.
- Integration role: programs the memory layout expected by hardware: frame buffers first, then header table, then 64-bit address table; software tracks per-frame state and advances the UF queue get pointer when frames are released in order.
- Risks: queue advancement logic is subtle and order-dependent; `BUG_ON(frame_get >= SCU_MAX_UNSOLICITED_FRAMES)` treats malformed address-table state as fatal; wrap logic around `SCU_MAX_UNSOLICITED_FRAMES-1` deserves careful review because off-by-one mistakes here would corrupt queue recycling.
- Study notes: release is not immediate unless the released frame matches the current software get pointer; null address-table entries are explicitly skipped before deciding whether the released frame can advance the queue.

## `sources/bpf-next/drivers/scsi/isci/unsolicited_frame_control.h`
- Purpose: type definitions and sizing macros for unsolicited-frame handling.
- Important symbols: `struct scu_unsolicited_frame_header`, `enum unsolicited_frame_state`, `struct sci_unsolicited_frame`, `struct sci_unsolicited_frame_control`, and size macros `SCI_UFI_BUF_SIZE`, `SCI_UFI_HDR_SIZE`, `SCI_UFI_TOTAL_SIZE`.
- Dependencies: includes `isci.h`; uses DMA address types and SCU constants to define buffer/header/address-table layout.
- Integration role: documents the software model corresponding to hardware DMA format: per-frame header metadata, payload buffer pointers, a 64-bit address table, and a software copy of the UF queue get pointer.
- Risks: the header uses bitfields for hardware-defined layout, so compiler/layout assumptions matter; comments note strict alignment requirements that callers must satisfy via the DMA allocation strategy.
- Study notes: `SCU_UNSOLICITED_FRAME_HEADER_DATA_DWORDS` is 15 because the first dword is reserved for hardware attributes; released vs empty frame state distinction is central to ordered reclamation.

## `sources/bpf-next/drivers/scsi/iscsi_boot_sysfs.c`
- Purpose: generic sysfs export layer for iSCSI boot metadata such as target, Ethernet, initiator, and ACPI/iBFT information.
- Important symbols: `struct iscsi_boot_attr`, `iscsi_boot_show_attribute()`, the `iscsi_boot_rd_attr` macro, `iscsi_boot_create_*()` helpers, and `iscsi_boot_destroy_kset()`.
- Dependencies: Linux kobject/sysfs APIs, `CAP_SYS_ADMIN` checks, and externally defined `struct iscsi_boot_kobj` / `struct iscsi_boot_kset` contracts from `<linux/iscsi_boot_sysfs.h>`.
- Integration role: drivers provide per-object `show`, `is_visible`, and `release` callbacks plus opaque `data`; this file creates the kobjects, groups attributes, exposes them under `firmware_kobj`, and owns lifetime cleanup.
- Risks: visibility dispatch is long hand-written `if` chains, so attribute/type mismatches are easy to introduce; reads are restricted to `CAP_SYS_ADMIN`; failure path intentionally nulls `release` before `kobject_put()` to avoid double-free assumptions.
- Study notes: object naming patterns are fixed (`target%d`, `ethernet%d`, `initiator`, `acpi_header`); `iscsi_boot_create_host_kset()` derives the root directory name as `iscsi_boot%u`.

## `sources/bpf-next/drivers/scsi/iscsi_tcp.c`
- Purpose: software iSCSI initiator transport over TCP, covering socket callback hookup, RX/TX datapath, session/connection lifecycle, and transport registration.
- Important symbols: RX path `iscsi_sw_tcp_recv()`, `iscsi_sw_tcp_data_ready()`, `iscsi_sw_tcp_recv_data_work()`; TX path `iscsi_sw_tcp_xmit_segment()`, `iscsi_sw_tcp_xmit()`, `iscsi_sw_tcp_pdu_xmit()`; lifecycle hooks `iscsi_sw_tcp_conn_bind()`, `*_create()`, `*_stop()`, `*_destroy()`, `iscsi_sw_tcp_session_create()`; transport table `iscsi_sw_tcp_transport`.
- Dependencies: libiscsi/libiscsi_tcp, kernel sockets/TCP (`tcp_read_sock`, `sock_sendmsg`, socket callbacks), SCSI host/session helpers, tracepoints, and module params `max_lun`, `recv_from_iscsi_q`, `debug_iscsi_tcp`.
- Integration role: registers an `iscsi_transport` named `"tcp"` and a `Scsi_Host` template; binds userspace-provided TCP sockets to libiscsi connections; translates libiscsi task/PDU abstractions into scatterlist or linear socket sends and incremental skb parsing on receive.
- Risks: callback replacement/restoration on `sk` is concurrency-sensitive; RX may run in softirq or queued work depending on `recv_from_iscsi_q`; `iscsi_sw_tcp_xmit_qlen()` returns `segment->total_copied - segment->total_size`, which is only sensible if negative/nonzero semantics are expected by callers and is worth double-checking.
- Study notes: header/data digests are appended/prepared in software; stable writes are advertised when data digesting is enabled; socket binding sets `sk_allocation = GFP_ATOMIC`, disables linger, and enables memalloc behavior for forward progress under memory pressure.

## `sources/bpf-next/drivers/scsi/iscsi_tcp.h`
- Purpose: private data structures for the software iSCSI/TCP transport.
- Important symbols: `struct iscsi_sw_tcp_send`, `struct iscsi_sw_tcp_conn`, `struct iscsi_sw_tcp_host`, and `struct iscsi_sw_tcp_hdrbuf`.
- Dependencies: includes `libiscsi.h` and `libiscsi_tcp.h`; ties libiscsi task/segment abstractions to a Linux `socket` plus callback bookkeeping.
- Integration role: `iscsi_sw_tcp_conn` is the per-connection private payload attached under `iscsi_tcp_conn`, holding the active socket, RX work item, send segments, saved socket callbacks, CRC state, and simple counters.
- Risks: `sock_lock` only protects socket access from control paths, not all datapath activity; callback fields must stay consistent with the bind/release logic in `iscsi_tcp.c`.
- Study notes: `iscsi_sw_tcp_hdrbuf` reserves room for base header, AHS, and optional digest in a single contiguous task buffer.

## `sources/bpf-next/drivers/scsi/jazz_esp.c`
- Purpose: platform front-end connecting the generic ESP SCSI core to MIPS JAZZ hardware and its VDMA engine.
- Important symbols: register accessors `jazz_esp_write8()` / `read8()`, DMA hooks `jazz_esp_send_dma_cmd()` / `dma_error()`, ops table `jazz_esp_ops`, and platform lifecycle `esp_jazz_probe()` / `esp_jazz_remove()`.
- Dependencies: JAZZ-specific DMA helpers (`vdma_*`), platform resources/IRQs, coherent DMA allocation for `command_block`, and the generic ESP layer via `esp_scsi.h`, `scsi_esp_register()`, and `scsi_esp_intr`.
- Integration role: fills `struct esp_driver_ops` so the shared ESP core can drive this machine’s MMIO and DMA model; probe wires resources, IRQ, SCSI ID, clock frequency, and registers the host.
- Risks: MMIO resources are used via raw `res->start` casts without `ioremap`; DMA register pointer is also a raw cast; error handling is mostly linear but depends on generic ESP cleanup being safe after partial init.
- Study notes: DMA direction is inverted at the VDMA layer (`write` selects `DMA_MODE_READ`); `jazz_esp_dma_drain()` is intentionally empty.

## `sources/bpf-next/drivers/scsi/lasi700.c`
- Purpose: PARISC front-end for NCR/Symbios 53c700/710 chips on LASI hardware.
- Important symbols: hardware ID table macros, `lasi700_probe()`, `lasi700_driver_remove()`, and `lasi700_template`.
- Dependencies: PARISC device/IRQ APIs, DMA mask setup, `ioremap`, and the generic NCR 53c700 core via `NCR_700_detect()`, `NCR_700_intr()`, and `NCR_700_release()`.
- Integration role: identifies LASI 700 vs 710 variants, fills `NCR_700_Host_Parameters` with per-chip endianness/clock/burst settings, creates a SCSI host, requests IRQ, and triggers `scsi_scan_host()`.
- Risks: probe assumes `ioremap()` succeeds without checking before use beyond later failure paths; cleanup depends on hostdata being retrievable from `host->hostdata[0]`; DMA mask result is ignored.
- Study notes: 700 variant forces little-endian-on-big-endian mode, while 710 enables `chip710`, `DMODE_FC2`, and burst length 8; core registers live at `dev->hpa.start + 0x100`.

## `sources/bpf-next/drivers/scsi/libfc/Makefile`
- Purpose: build manifest for the `libfc` Fibre Channel library.
- Important symbols/configuration: `obj-$(CONFIG_LIBFC) += libfc.o` and the `libfc-objs` list.
- Dependencies: compilation is gated entirely by `CONFIG_LIBFC`; object aggregation includes discovery, exchange, ELS/CT, frame, local/remote port, FCP, and NPIV support units.
- Integration role: defines `libfc.o` as a multi-object convenience library used by FC/FCoE initiator/target drivers.
- Risks: none in logic, but object ordering matters for symbol resolution only insofar as normal kernel build handles it.
- Study notes: files covered in this work item (`fc_disc.o`, `fc_elsct.o`, `fc_exch.o`) are central protocol/control-plane pieces rather than data-path-only helpers.

## `sources/bpf-next/drivers/scsi/libfc/fc_disc.c`
- Purpose: Fibre Channel target discovery layer, including full discovery via Name Server `GPN_FT`, selective rediscovery via RSCN, and remote-port lifecycle coordination.
- Important symbols: `fc_disc_start()`, `fc_disc_restart()`, `fc_disc_gpn_ft_req()` / `_resp()` / `_parse()`, `fc_disc_recv_rscn_req()`, `fc_disc_gpn_id_req()` / `_resp()`, `fc_disc_done()`, and stop helpers.
- Dependencies: libfc local/remote port objects, CT/ELS frame helpers, delayed work, `fc_rport_*` login/logoff/create/destroy APIs, and FC-GS name-service structures.
- Integration role: installs discovery callbacks into `lport->tt`, manages `disc->rports`, and turns directory-service results into `fc_rport_priv` objects marked with a discovery generation (`disc_id`).
- Risks: strict mutex rules are documented up front; parsing handles split CT records across frames via `partial_buf`, which is easy to get wrong; rediscovery can be triggered broadly if any RSCN page uses non-port address formats or if single-port rediscovery errors out.
- Study notes: `disc_id` is advanced to a new odd nonzero generation before a new sweep; `fc_disc_done()` logs in ports found in the latest pass and logs off stale ones; `FC_FS_RJT_UNABL` + `FC_FS_EXP_FTNR` is treated as discovery success, not failure.

## `sources/bpf-next/drivers/scsi/libfc/fc_elsct.c`
- Purpose: small wrapper layer for sending FC ELS and CT requests and classifying their responses.
- Important symbols: `fc_elsct_send()`, `fc_elsct_init()`, and `fc_els_resp_type()`.
- Dependencies: `fc_encode.h` for payload construction, `fc_fill_fc_hdr()`, `fc_exch_seq_send()`, and FC header / CT / ELS definitions.
- Integration role: chooses ELS vs CT encoding based on opcode range, fills the FC header, and dispatches through the exchange manager with timeout/callback support; also exposes a helper for human-readable debug messages.
- Risks: opcode-range dispatch for ELS is simple and assumes all relevant ELS opcodes fall in the contiguous tested range; failures free the frame and return `NULL`, so callers must treat allocation/fill errors the same as send setup failure.
- Study notes: CT requests may rewrite `did` during `fc_ct_fill()` so the final FC header targets the correct well-known service.

## `sources/bpf-next/drivers/scsi/libfc/fc_encode.h`
- Purpose: inline frame-construction helpers for FC ELS, Name Server CT, and FDMI management requests.
- Important symbols: `FC_FCTL_REQ`, `FC_FCTL_RESP`, `struct fc_ct_req`, and helper families `fc_ct_ns_fill()`, `fc_ct_ms_fill()`, `fc_ct_fill()`, `fc_els_fill()`, plus specific fillers like `fc_plogi_fill()`, `fc_flogi_fill()`, `fc_prli_fill()`, `fc_scr_fill()`.
- Dependencies: FC protocol headers, host attribute accessors (`fc_host_*`), `init_utsname()`, and `get/put_unaligned_be*` helpers for wire-format writes.
- Integration role: centralizes wire-format population so higher layers can allocate a frame, call a fill helper, and hand it to `fc_elsct_send()` or related transmit code without duplicating protocol encoding.
- Risks: many request sizes are manually computed, especially FDMI attribute blocks; the code assumes sufficient frame allocation size and correct host string lengths; protocol correctness depends on careful big-endian field packing.
- Study notes: `fc_ct_ms_fill()` is especially dense and exposes most FDMI v1/v2 attribute coverage; `fc_els_fill()` only supports the visible subset of ELS opcodes and returns `-EINVAL` otherwise.

## `sources/bpf-next/drivers/scsi/libfc/fc_exch.c`
- Purpose: core Fibre Channel exchange/sequence manager for libfc, handling XID allocation, request/response tracking, timeouts, aborts, recovery qualifiers, BLS/ELS control handling, and dispatch of received frames.
- Important symbols: manager structures `fc_exch_mgr`, `fc_exch_pool`, `fc_exch_mgr_anchor`; send/alloc APIs `fc_exch_seq_send()`, `fc_seq_send()`, `fc_seq_start_next()`, `fc_seq_set_resp()`, `fc_exch_done()`; receive path `fc_exch_recv()` and helpers for request/response/BLS routing; reset/admin APIs `fc_exch_mgr_alloc()`, `fc_exch_mgr_add()`, `fc_exch_mgr_reset()`, `fc_exch_mgr_free()`, `fc_setup_exch_mgr()`.
- Dependencies: libfc frame/port APIs, mempools, percpu allocation, ordered workqueue for timeout handling, FC-FS2 control semantics, and higher-level receive callbacks such as `fc_lport_recv()`.
- Integration role: this is the control core beneath ELS/CT, discovery, and FCP traffic. It owns XID space, binds incoming frames to existing exchanges or creates responder exchanges, invokes upper-layer response callbacks, and performs FC-defined abort/REC/RRQ flows.
- Risks: concurrency is complex: pool lock vs exchange lock ordering, response-handler serialization (`resp_active`, `resp_task`, waitqueue), timeout work retaining references, and reset/cleanup racing with callbacks. The quarantine path and per-CPU XID mapping also merit careful study.
- Study notes: XIDs encode CPU in low bits via `fc_cpu_mask`/`fc_cpu_order`; responder exchanges flip originator/responder IDs and move the allocated XID into `rxid`; REC/RRQ support is implemented with `ESB_ST_REC_QUAL`; `fc_exch_recv()` dispatches primarily by `fh_type` and `F_CTL` `EX_CTX`/`SEQ_CTX` bits.

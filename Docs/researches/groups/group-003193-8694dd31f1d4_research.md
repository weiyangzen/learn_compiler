## `sources/bpf-next/drivers/scsi/csiostor/csio_scsi.c`
Purpose: main Chelsio FCoE SCSI datapath and error-recovery implementation. It builds firmware work requests for SCSI/FCP I/O, runs the per-I/O state machine, handles completions, exposes a few sysfs controls, and owns SCSI host template callbacks.

Important symbols/configuration:
- Global tunables: `csio_scsi_eqsize`, `csio_scsi_iqlen`, `csio_scsi_ioreqs`, `csio_max_scan_tmo`, `csio_delta_scan_tmo`, `csio_lun_qdepth`, internal `csio_ddp_descs`.
- WR builders: `csio_scsi_cmd`, `csio_scsi_read`, `csio_scsi_write`, `csio_scsi_abrt_cls`, plus helpers for FCP payloads and DSGL layout.
- DDP path: `csio_setup_ddp()` falls back to driver-owned buffers when SG entries are not page-aligned/page-contiguous enough for direct placement.
- I/O state machine: `csio_scsis_uninit`, `io_active`, `tm_active`, `aborting`, `closing`, `shost_cmpl_await`.
- Host callbacks: `csio_queuecommand`, `csio_eh_abort_handler`, `csio_eh_lun_reset_handler`, `csio_sdev_*`, `csio_scan_finished`.

Dependencies:
- Linux SCSI core and FC transport APIs.
- Internal hardware/node abstractions from `csio_hw.h`, `csio_lnode.h`, `csio_rnode.h`, `csio_init.h`.
- Queue/WR services from `csio_wr.h`.
- Firmware opcodes/status/layouts from `t4fw_api_stor.h` via included headers.

Integration role:
- Sits between the Linux SCSI midlayer and Chelsio firmware queues.
- Converts `scsi_cmnd` into Chelsio firmware WRs, posts them on egress queues, and translates firmware completion status back into `scsi_done()` results.
- Coordinates higher-level cleanup by gathering active I/Os by lnode/rnode/LUN and driving abort/close/reset flows.

Risks:
- `csio_store_dbg_level()` appears wrong: `if (sscanf(buf, "%i", &dbg_level)) return -EINVAL;` rejects successful parses, and returns `0` instead of `count` on success.
- Multiple paths rely on strict lock rules (`hw->lock`, freelist lock, dropped locks around sleep/callbacks); any caller misuse can corrupt active queues or race completion.
- Abort/close semantics are subtle: the same `ioreq` is reused for the abort WR, so state transitions and `wr_status` rewriting are easy places for regressions.
- DDP fallback mutates `req->nsge` to the number of internal buffers, so later code must not assume it still reflects the original SGL count.

Study notes:
- Read this file as four layers: WR construction, state machine, completion/error translation, then SCSI host/sysfs glue.
- The most important cross-file contract is `cookie = (uintptr_t)req`; completions recover the live `csio_ioreq` from firmware WRs.
- `csio_scsis_shost_cmpl_await` is the special case for I-T nexus loss ordering: completions are delayed until remote-device loss reporting catches up.

## `sources/bpf-next/drivers/scsi/csiostor/csio_scsi.h`
Purpose: public interface and core data structures for the Chelsio SCSI module.

Important symbols/configuration:
- Queue/I/O sizing constants: `CSIO_SCSI_MAX_SGE`, timeout constants, `CSIO_SCSI_IQ_WRSZ`, `CSIO_SCSI_RSP_LEN`.
- `csio_scsi_cmnd(req)` aliases `ioreq->scratch1` to the current `scsi_cmnd *`.
- `struct csio_scsi_stats` tracks datapath and recovery counters.
- `struct csio_scsim` owns active/free/DDP queues plus protocol sizes and lock.
- `enum csio_scsi_ev` and inline wrappers (`csio_scsi_start_io`, `csio_scsi_abort`, etc.) define the state-machine API.
- `struct csio_cmd_priv` is per-command private storage in `cmd_size`.

Dependencies:
- Linux SCSI headers, FC FCP definitions, and internal `csio_defs.h` / `csio_wr.h`.

Integration role:
- Shared contract between SCSI core logic (`csio_scsi.c`) and the rest of the driver.
- Exposes initialization, queue cleanup, completion handling, and queue configuration entry points.

Risks:
- `scratch1`/`scratch2` are weakly typed scratch slots; correctness depends on all users honoring the implicit conventions.
- Inline freelist helpers update stats directly and assume callers already hold the right lock where needed.

Study notes:
- The comment explaining `CSIO_SCSI_MAX_SGE` matters because it ties SGL capacity directly to the 512-byte firmware WR size limit.
- The state-machine helper inlines are minimal wrappers around `csio_post_event()`, so behavior lives in `csio_scsi.c`.

## `sources/bpf-next/drivers/scsi/csiostor/csio_wr.c`
Purpose: queue-management and SGE/firmware-mailbox support for Chelsio work requests.

Important symbols/configuration:
- Interrupt coalescing controls: `csio_intr_coalesce_cnt`, `csio_intr_coalesce_time`, internal register selectors.
- Queue lifecycle: `csio_wr_alloc_q`, `csio_wr_iq_create`, `csio_wr_eq_create`, `csio_wr_destroy_queues`.
- Fast-path queue ops: `csio_wr_get`, `csio_wr_copy_to_wrp`, `csio_wr_issue`, `csio_wr_process_iq`.
- SGE initialization: `csio_wr_sge_init`, `csio_wr_fixup_host_params`, `csio_wr_get_sge`, `csio_wr_set_sge`.
- Module lifecycle: `csio_wrm_init`, `csio_wrm_exit`.

Dependencies:
- Register definitions from `t4_values.h`, mailbox helpers from `csio_mb.h`, queue/data definitions from `csio_wr.h`, hardware accessors from `csio_hw.h`.

Integration role:
- Abstracts DMA queue memory, firmware queue IDs, freelists, and ingress processing for upper modules like SCSI.
- Provides the credit-based egress queue allocator used by `csio_scsi.c` when it builds WRs.

Risks:
- Queue credit math in `csio_wr_get()` is foundational; any off-by-one error here would break all WR producers.
- Ingress processing mixes CPL, freelist, and forwarded interrupt entries; handler correctness depends on footer parsing and generation-bit discipline.
- `csio_wr_alloc_q()` recurses to allocate a freelist for an ingress queue; partial-failure cleanup is nontrivial and worth auditing.

Study notes:
- The key split is egress producer logic (`csio_wr_get`/`issue`) versus ingress consumer logic (`csio_wr_process_iq`).
- `csio_wr_process_fl()` explains how payload bytes are reconstructed from freelist buffers and passed to higher layers as `csio_fl_dma_buf`.

## `sources/bpf-next/drivers/scsi/csiostor/csio_wr.h`
Purpose: type/macro definitions for Chelsio work-request queues, SGE parameters, and generic I/O request objects.

Important symbols/configuration:
- Firmware-facing constants for queue context fields and response types.
- `struct csio_iq_params` / `struct csio_eq_params` model FW mailbox payloads for IQ/EQ setup.
- `struct csio_ioreq` is the generic request object shared by the SCSI layer; it embeds the state machine, DMA response buffer, callback, scratch fields, DDP metadata, and completion object.
- Queue metadata types: `struct csio_q`, `struct csio_iqwr_footer`, `struct csio_fl_dma_buf`, `struct csio_wrm`, `struct csio_sge`.
- Extensive accessor macros like `csio_q_iqid`, `csio_q_eqid`, `csio_q_eq_wrap`.

Dependencies:
- Internal `csio_defs.h`, firmware headers `t4fw_api.h` and `t4fw_api_stor.h`.

Integration role:
- Shared ABI between queue-management code and upper modules that submit or consume WRs.
- Encodes how software queue state maps onto firmware queue context and DMA memory.

Risks:
- Macro-heavy accessors improve brevity but hide types and make misuse easier.
- `struct csio_ioreq`’s scratch fields and callback contract are central and lightly guarded.

Study notes:
- `struct csio_ioreq` is the bridge object to track across files.
- `csio_wr_status()` is the generic way upper layers decode completion status from returned WRs.

## `sources/bpf-next/drivers/scsi/csiostor/t4fw_api_stor.h`
Purpose: storage/FCoE-specific firmware ABI definitions used by the Chelsio driver.

Important symbols/configuration:
- Storage WR opcodes: `FW_SCSI_WRITE_WR`, `FW_SCSI_READ_WR`, `FW_SCSI_CMD_WR`, `FW_SCSI_ABRT_CLS_WR`, etc.
- On-wire/mailbox structures: `fw_scsi_*_wr`, `fw_rdev_wr`, `fw_fcoe_*_cmd`.
- Bitfield macros for encoding/decode of ports, FCFI, VNPI, abort sub-opcodes, and related flags.
- Enumerations for FCoE link state, protocol type, remote-port types, and event causes.

Dependencies:
- Meant to be included by driver code that builds or decodes firmware-facing structures; it does not include behavior itself.

Integration role:
- Defines the binary layout that `csio_scsi.c` and `csio_wr.*` must honor when placing WRs into DMA queues or decoding responses.

Risks:
- This is ABI-critical: field ordering, sizes, and bit shifts must exactly match firmware expectations.
- Drivers cast raw DMA memory directly to these structs, so alignment and endianness correctness are mandatory.

Study notes:
- The SCSI path mainly uses the `fw_scsi_*_wr` structs plus `SCSI_ABORT` / `SCSI_CLOSE`.
- Keep this file in mind when reading the WR builder helpers: most of those functions are filling these exact structs plus appended immediate payloads/SGLs.

## `sources/bpf-next/drivers/scsi/cxgbi/Kconfig`
Purpose: top-level Kconfig aggregator for Chelsio iSCSI offload drivers.

Important symbols/configuration:
- Only two `source` lines, pulling in `cxgb3i` and `cxgb4i` subdriver Kconfig files.

Dependencies:
- Kconfig inclusion mechanism.

Integration role:
- Ensures both T3 and T4 Chelsio iSCSI drivers appear under the SCSI configuration tree.

Risks:
- No local logic; correctness depends on included sub-Kconfig files.

Study notes:
- This file is purely composition, not policy.

## `sources/bpf-next/drivers/scsi/cxgbi/Makefile`
Purpose: top-level build rules for Chelsio iSCSI offload code.

Important symbols/configuration:
- Adds `drivers/net/ethernet/chelsio/libcxgb` to include path.
- Builds shared `libcxgbi.o` plus the chipset-specific subdirectory based on `CONFIG_SCSI_CXGB3_ISCSI` or `CONFIG_SCSI_CXGB4_ISCSI`.

Dependencies:
- Kernel kbuild variables and the shared library object `libcxgbi.o`.

Integration role:
- Wires common iSCSI offload support together with either T3 or T4 transport-specific code.

Risks:
- Shared-object linkage means API drift between `libcxgbi` and subdrivers would surface at compile or runtime.

Study notes:
- This layout implies `cxgb3i.c` is not standalone; a substantial amount of behavior lives in the shared library.

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb3i/Kbuild`
Purpose: cxgb3i-specific kbuild fragment.

Important symbols/configuration:
- Adds include paths for the cxgb3 net driver and shared Chelsio library headers.
- Builds `cxgb3i.o` when `CONFIG_SCSI_CXGB3_ISCSI` is enabled.

Dependencies:
- Header trees under `drivers/net/ethernet/chelsio/cxgb3` and `libcxgb`.

Integration role:
- Supplies chipset-specific header visibility required by `cxgb3i.c`.

Risks:
- Build breakage if upstream directory layout or header names change.

Study notes:
- This confirms `cxgb3i.c` consumes low-level cxgb3 transport/CPL definitions directly.

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb3i/Kconfig`
Purpose: configuration entry for Chelsio T3 iSCSI offload support.

Important symbols/configuration:
- `config SCSI_CXGB3_ISCSI`
- Depends on `PCI && INET`
- Selects `NETDEVICES`, `ETHERNET`, `NET_VENDOR_CHELSIO`, `CHELSIO_T3`, `CHELSIO_LIB`, `SCSI_ISCSI_ATTRS`

Dependencies:
- T3 Ethernet/offload stack and SCSI iSCSI attribute support.

Integration role:
- Exposes the T3 iSCSI offload driver to kernel configuration and pulls in the required Chelsio network stack pieces.

Risks:
- Uses `select`, so enabling it can force substantial networking dependencies.

Study notes:
- This is a pure enablement file; transport behavior is all in `cxgb3i.c` plus shared code.

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb3i/cxgb3i.c`
Purpose: T3-specific Chelsio iSCSI offload driver. It registers with the cxgb3 offload stack, defines CPL handlers, manages offloaded TCP/iSCSI connections, programs DDP/pagepod resources, and hooks into the generic iSCSI transport layer.

Important symbols/configuration:
- Module params: `dbg_level`, `cxgb3i_rcv_win`, `cxgb3i_snd_win`, `cxgb3i_rx_credit_thres`, `cxgb3i_max_connect`, `cxgb3i_sport_base`.
- Registration objects: `t3_client`, `cxgb3i_host_template`, `cxgb3i_iscsi_transport`.
- Connection TX/RX/CPL path: `send_act_open_req`, `send_close_req`, `send_abort_req`, `send_abort_rpl`, `send_rx_credits`, `push_tx_frames`, `do_act_establish`, `do_act_open_rpl`, `do_peer_close`, `do_close_con_rpl`, `do_abort_req`, `do_abort_rpl`, `do_iscsi_hdr`, `do_wr_ack`.
- Offload/DDP setup: `cxgb3i_ofld_init`, `cxgb3i_ddp_init`, `ddp_set_map`, `ddp_clear_map`, `ddp_setup_conn_pgidx`, `ddp_setup_conn_digest`.
- Device lifecycle: `cxgb3i_dev_open`, `cxgb3i_dev_close`, `cxgb3i_dev_event_handler`, module init/exit.

Dependencies:
- Linux module/SCSI/iSCSI core APIs.
- cxgb3 offload/CPL infrastructure: `common.h`, `t3_cpl.h`, `t3cdev.h`, `cxgb3_offload.h`, `firmware_exports.h`.
- Shared cxgbi library via `../libcxgbi.h`.

Integration role:
- Adapts generic `cxgbi` iSCSI session/connection logic to Chelsio T3 hardware and firmware protocols.
- Registers as a `cxgb3_client`, allocates TIDs/ATIDs/L2T entries, and translates CPL events into generic socket/session actions.

Risks:
- Heavy stateful interaction between host-side socket state (`csk->state`, flags, WR credits) and hardware CPL replies; races are explicitly handled but complex.
- Preallocated close/abort CPL SKBs are required for error handling under memory pressure; failures here change recovery behavior.
- `do_iscsi_hdr()` assumes specific coalesced-CPL layout and manually peeks footer-like data from the skb tail, so format drift would be dangerous.

Study notes:
- Read in three passes: registration/templates, CPL send/receive state machine, then DDP programming.
- `push_tx_frames()` is the critical transmit scheduler: it accounts WR credits, prepends `tx_data_wr`, and decides when to request completion.
- `cxgb3i_ddp_init()` shows how firmware-reported pagepod bounds are converted into cxgbi tag format and capability wiring.

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb3i/cxgb3i.h`
Purpose: small T3-specific header for host-queue sizing, tx headroom, private IPv4 helpers, CPL handler declaration, and local CPL layouts.

Important symbols/configuration:
- `CXGB3I_SCSI_HOST_QDEPTH`, `CXGB3I_MAX_LUN`, `CXGB3I_TX_HEADER_LEN`.
- `cxgb3i_get_private_ipv4addr()` / `cxgb3i_set_private_ipv4addr()` manipulate `port_info` iSCSI-private IPv4 state.
- Local CPL structs: `cpl_iscsi_hdr_norss`, `cpl_rx_data_ddp_norss`.

Dependencies:
- Expects cxgb3 networking types like `struct port_info`, `netdev_priv()`, `ETH_ALEN`, and CPL opcode/tid layouts.

Integration role:
- Provides T3-only constants and helpers used by `cxgb3i.c`.

Risks:
- The private IPv4 helpers write directly into netdev private storage; they depend on the cxgb3 `port_info` layout.
- The local CPL structs are binary-layout sensitive.

Study notes:
- `CXGB3I_TX_HEADER_LEN` explains why the driver reserves skb headroom before offloaded sends.
- The `_norss` CPL structs correspond to the receive-path parsing in `do_iscsi_hdr()`.

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb4i/Kbuild`
Purpose: cxgb4i-specific kbuild fragment.

Important symbols/configuration:
- Adds include paths for cxgb4 and shared Chelsio library headers.
- Builds `cxgb4i.o` when `CONFIG_SCSI_CXGB4_ISCSI` is enabled.

Dependencies:
- `drivers/net/ethernet/chelsio/cxgb4` and `libcxgb` headers.

Integration role:
- Build glue for the T4 iSCSI offload driver.

Risks:
- No logic beyond include/build wiring.

Study notes:
- Mirrors the T3 Kbuild structure with chipset-specific include roots.

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb4i/Kconfig`
Purpose: configuration entry for Chelsio T4 iSCSI offload support.

Important symbols/configuration:
- `config SCSI_CXGB4_ISCSI`
- Depends on `PCI && INET`, `PTP_1588_CLOCK_OPTIONAL`, `THERMAL || !THERMAL`, `ETHERNET`, `TLS || TLS=n`
- Selects `NET_VENDOR_CHELSIO`, `CHELSIO_T4`, `CHELSIO_LIB`, `SCSI_ISCSI_ATTRS`

Dependencies:
- T4 Ethernet stack and several subsystem availability constraints.

Integration role:
- Exposes the T4 driver and ensures supporting Chelsio/network pieces are present.

Risks:
- Dependency surface is broader than T3, especially the optional subsystem gating.

Study notes:
- The `THERMAL || !THERMAL` and `TLS || TLS=n` patterns are build-compatibility guards rather than functional logic.

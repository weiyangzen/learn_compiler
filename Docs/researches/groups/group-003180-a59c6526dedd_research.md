## `sources/bpf-next/drivers/scsi/atp870u.c`
Purpose: full legacy PCI SCSI host driver for ACARD AEC-6710/6712/67160/67162 family. It owns probe/remove, chip-specific init, device discovery/negotiation, request queueing, DMA setup, and interrupt-driven completion.

Important symbols/configuration:
- `atp870u_intr_handle()`: central ISR; decodes controller status, handles reselection, DMA restart, transfer accounting, and command completion.
- `atp870u_queuecommand_lck()` + `send_s870()`: SCSI midlayer entry and hardware submit path. `send_s870()` builds PRD tables from `scsi_dma_map()` SG lists and kicks PCI DMA.
- `tscam()` / `fun_scam()`: SCAM bus-ID assignment logic before normal scan.
- `atp870_init()`, `atp880_init()`, `atp885_init()`: per-chip register layout/setup paths.
- `atp_is()`: synchronous bus scan plus INQUIRY, wide negotiation, sync negotiation, and limited Ultra3/LVD probing.
- `atp870u_probe()`, `atp870u_remove()`, `atp870u_template`, `atp870u_driver`: PCI/SCSI registration surface.

Dependencies:
- Linux PCI, DMA, IRQ, proc/seq, and SCSI host APIs.
- Hardware access is raw `inb/outb/inw/outw/inl/outl` through small wrappers (`atp_readb_io`, `atp_writeb_pci`, etc.).
- Relies on constants/types from `atp870u.h` and PCI IDs from kernel headers.

Integration role:
- Registers as a `pci_driver`, allocates a `Scsi_Host`, then exposes commands through `scsi_host_template.queuecommand`.
- Uses per-target coherent PRD tables and per-channel queues; completion calls `scsi_done()` after `scsi_dma_unmap()`.

Risks:
- Large amount of magic register programming and status codes; correctness is hardware-contract-dependent.
- Busy-wait loops are common; several have weak/no timeout handling.
- Concurrency state (`last_cmd`, `working`, `in_snd`, `in_int`) is hand-rolled and fragile.
- `atp_is()` contains a comment flagging a possible merge bug in the non-880/885 path.
- `atp870u_abort()` is effectively diagnostic only; it logs state and returns `SUCCESS`, so EH recovery is intentionally incomplete.
- PRD math updates DMA addresses/lengths in-place; easy area for off-by-one or endian mistakes.

Study notes:
- Best execution trace is `queuecommand -> send_s870 -> DMA/register start -> atp870u_intr_handle -> scsi_done`.
- Device discovery happens before normal SCSI scan: `probe -> init_tables -> chip init -> tscam/atp_is -> request_irq -> scsi_add_host -> scsi_scan_host`.
- The file is strongly split by chip family: plain 870/876, 880, and 885 dual-channel behavior.

## `sources/bpf-next/drivers/scsi/atp870u.h`
Purpose: private driver header defining queue sizes, PCI device IDs, and the controller state block shared across the driver.

Important symbols/configuration:
- Queue/limits: `qcnt=32`, `ATP870U_SCATTER=128`, `ATP870U_MAX_SECTORS=128`, `MAX_SCSI_ID=16`.
- Chip IDs: `ATP885_DEVID`, `ATP880_DEVID1`, `ATP880_DEVID2`.
- `struct atp_unit`: top-level adapter state with base/io/pci ports, per-channel queue state, negotiation maps, target tables, and PCI/SCSI host backpointers.
- Nested `struct atp_id`: per-target transfer state, including `prd_table`, `prd_bus`, moving `prdaddr`, `last_len`, `tran_len`, `dirct`, and `curr_req`.

Dependencies:
- Kernel scalar types and DMA address type.
- Forward use of SCSI/PCI structs is satisfied by C file include order rather than this header alone.

Integration role:
- `hostdata`/`shost_priv()` payload for the SCSI host.
- Encodes the full runtime model: 2 channels, 16 targets each, circular pending queues, one active request per target.

Risks:
- Layout is tightly coupled to old driver logic and magic dimensions.
- State is mostly byte/bitfield-by-convention, not type-safe.
- `prdaddr` is mutable runtime state distinct from `prd_bus`; readers must not confuse base vs current DMA pointer.

Study notes:
- Read this header first to understand every array index in `atp870u.c`.
- The key mental model is per-channel scheduler state plus per-target DMA/request state.

## `sources/bpf-next/drivers/scsi/be2iscsi/Kconfig`
Purpose: Kconfig entry enabling the Emulex/Broadcom BladeEngine 2 iSCSI driver.

Important symbols/configuration:
- `config BE2ISCSI`
- `tristate`, so it can be built-in, module, or disabled.
- Depends on `PCI && SCSI && NET`.
- Selects `SCSI_ISCSI_ATTRS`, `ISCSI_BOOT_SYSFS`, and `IRQ_POLL`.

Dependencies:
- Hard dependency on PCI transport and both storage/network stacks.
- `IRQ_POLL` selection matches the driver’s use of interrupt polling objects.

Integration role:
- Build-time gate for all `drivers/scsi/be2iscsi/*` sources.

Risks:
- `select` forces supporting subsystems on; kernel integrators need to account for that footprint.

Study notes:
- This file is the top-level feature switch; check it before following build/link relationships.

## `sources/bpf-next/drivers/scsi/be2iscsi/Makefile`
Purpose: build manifest for the `be2iscsi` driver.

Important symbols/configuration:
- `obj-$(CONFIG_BE2ISCSI) += be2iscsi.o`
- Composite object members: `be_iscsi.o be_main.o be_mgmt.o be_cmds.o`

Dependencies:
- Directly tied to `CONFIG_BE2ISCSI`.

Integration role:
- Shows the driver is split into transport/session logic (`be_iscsi`), core/HBA logic (`be_main`), management helpers (`be_mgmt`), and mailbox/firmware command logic (`be_cmds`).

Risks:
- None in logic, but it exposes the true compilation unit boundaries.

Study notes:
- Useful as a map: the provided subset only covers part of the final linked driver.

## `sources/bpf-next/drivers/scsi/be2iscsi/be.h`
Purpose: core internal definitions for queue management, DMA buffers, controller mailbox state, and bitfield packing helpers used across the `be2iscsi` driver.

Important symbols/configuration:
- Queue constants: `MCC_Q_LEN`, `MCC_CQ_LEN`, `MAX_MCC_CMD`, generation IDs `BE_GEN2/3/4`.
- `struct be_dma_mem`, `struct be_queue_info`: generic DMA-backed ring abstractions.
- Inline queue helpers: `MODULO`, `index_inc`, `queue_head_node`, `queue_tail_node`, `queue_head_inc`, `queue_tail_inc`.
- `struct be_eq_obj`, `struct be_mcc_obj`, `struct be_ctrl_info`: core event/MCC/control plane objects.
- AMAP helpers: `amap_mask`, `amap_set`, `amap_get`, `AMAP_SET_BITS`, `AMAP_GET_BITS`.
- Endian conversion helper: `swap_dws()` via `be_dws_cpu_to_le` / `be_dws_le_to_cpu`.

Dependencies:
- PCI, VLAN, irq-poll kernel headers.
- Pulls in protocol command layout via `#include "be_cmds.h"`.

Integration role:
- Shared plumbing layer between mailbox command code, IRQ/event code, and higher iSCSI logic.
- `be_ctrl_info` is the mailbox/MCC synchronization anchor: `mbox_lock`, `mcc_lock`, waitqueues, tag state, DMA buffers.

Risks:
- `MODULO()` assumes queue length is a power of two; misuse breaks indexing silently except for `WARN_ON`.
- AMAP macros depend on pseudo-struct layout and exact field sizes; they are compact but brittle.
- `queue_*_node()` does pointer arithmetic on `void *`, relying on kernel compiler behavior.

Study notes:
- Understand `be_queue_info` and MCC tag bookkeeping before reading `be_cmds.c`.
- AMAP pseudo-structures are not wire structs; they exist to compute bit offsets/masks.

## `sources/bpf-next/drivers/scsi/be2iscsi/be_cmds.c`
Purpose: firmware command/control-plane implementation for `be2iscsi`: mailbox submission, MCC ring allocation/completion, async event handling, queue creation/destruction, firmware capability queries, and error detection.

Important symbols/configuration:
- MCC lifecycle: `alloc_mcc_wrb()`, `free_mcc_wrb()`, `be_mcc_notify()`, `beiscsi_mccq_compl_wait()`, `beiscsi_process_mcc_compl()`, `__beiscsi_mcc_compl_status()`.
- Mailbox path: `be_mbox_db_ready_poll()`, `be_mbox_notify()`, `beiscsi_process_mbox_compl()`.
- Command builders: `be_wrb_hdr_prepare()`, `be_cmd_hdr_prepare()`, `be_cmd_page_addrs_prepare()`.
- Queue/resource creation: `beiscsi_cmd_eq_create()`, `beiscsi_cmd_cq_create()`, `beiscsi_cmd_mccq_create()`, `be_cmd_create_default_pdu_queue()`, `be_cmd_wrbq_create()`, `be_cmd_iscsi_post_sgl_pages()`, `beiscsi_cmd_q_destroy()`.
- HBA/FW setup: `beiscsi_check_supported_fw()`, `beiscsi_get_fw_config()`, `beiscsi_get_port_name()`, `beiscsi_set_host_data()`, `beiscsi_set_uer_feature()`, `beiscsi_init_sliport()`.
- Async/error handling: `beiscsi_process_async_event()`, `beiscsi_detect_ue()`, `beiscsi_detect_tpe()`.

Dependencies:
- Uses types/macros from `be.h`, `be_cmds.h`, `be_main.h`, `be_mgmt.h`, and iSCSI protocol headers.
- Depends heavily on MMIO/PCI config reads and DMA-coherent allocations.

Integration role:
- This file is the driver’s firmware ABI layer.
- Higher-level connection/session code issues management operations through these command helpers, while lower-level interrupt code feeds MCC completions back into the tag/waitqueue machinery here.

Risks:
- Tag lifecycle is subtle: timeout path intentionally delays freeing until late FW completion arrives.
- Some commands mutate `q_mem->dma` during page posting (`be_cmd_iscsi_post_sgl_pages()`); callers must treat that buffer descriptor carefully.
- Mix of embedded and non-embedded mailbox payloads means cleanup paths differ.
- Error handling often logs and returns generic `-EIO`/`-EBUSY`; root-cause detail is mostly in logs.
- Doorbell polling and firmware readiness checks are synchronous and can stall init paths.

Study notes:
- Read in layers: WRB/tag allocation, mailbox doorbell protocol, then individual command constructors.
- `beiscsi_get_fw_config()` is the key resource-discovery routine; it explains ULP/CID/ICD topology used elsewhere.
- Async SLI/link events mutate `phba->state` and can trigger boot-session work or session failure propagation.

## `sources/bpf-next/drivers/scsi/be2iscsi/be_cmds.h`
Purpose: firmware ABI description header for `be2iscsi`, containing WRB/CQE formats, opcodes, mailbox semantics, AMAP pseudo-structs, and command/request/response layouts.

Important symbols/configuration:
- Core transport structs: `be_mcc_wrb`, `be_mcc_compl`, `be_mcc_mailbox`, `be_sge`.
- Status and timeout macros: `MCC_STATUS_*`, `CQE_STATUS_*`, `BEISCSI_HOST_MBX_TIMEOUT`, `BEISCSI_FW_MBX_TIMEOUT`.
- Doorbell/register definitions: `MPU_MAILBOX_DB_*`, `DB_MCCQ_*`, `SLIPORT_*`, async trailer masks.
- Command opcodes for common and iSCSI subsystems.
- Many request/response structs for queue create/destroy, NIC/IP/VLAN config, cleanup, offload, firmware config, session info, etc.
- AMAP pseudo-structures for queue context packing: `amap_eq_context`, `amap_cq_context`, `amap_mcc_context`, default PDU contexts, solicited CQEs, etc.

Dependencies:
- Kernel endianness types and networking/iSCSI constants.
- Consumed by both `be_cmds.c` and higher driver layers.

Integration role:
- Defines the stable software-to-firmware contract for this driver.
- Helper inlines `embedded_payload()` and `nonembedded_sgl()` are the main typed accessors into WRB payload storage.

Risks:
- ABI structs must match firmware exactly; padding/endian mistakes would be catastrophic.
- Pseudo-AMAP types are easy to misunderstand as real wire structs.
- Many numeric constants are protocol-specific and only validated indirectly at runtime.

Study notes:
- Treat this as the reference map for every firmware mailbox operation.
- Separate true wire structs from pseudo-bitfield layouts when reading call sites.

## `sources/bpf-next/drivers/scsi/be2iscsi/be_iscsi.c`
Purpose: iSCSI transport-facing logic for sessions, connections, endpoints, iface sysfs/config operations, connection offload start, CID allocation, and endpoint teardown.

Important symbols/configuration:
- Session/conn lifecycle: `beiscsi_session_create()`, `beiscsi_session_destroy()`, `beiscsi_conn_create()`, `beiscsi_conn_bind()`, `beiscsi_conn_start()`.
- Endpoint lifecycle: `beiscsi_ep_connect()`, `beiscsi_open_conn()`, `beiscsi_ep_poll()`, `beiscsi_ep_disconnect()`, `beiscsi_conn_close()`.
- Interface management: `beiscsi_iface_create_default()`, `beiscsi_iface_destroy_default()`, `beiscsi_iface_set_param()`, `beiscsi_iface_get_param()`.
- Host/endpoint parameter exposure: `beiscsi_get_host_param()`, `beiscsi_ep_get_param()`, `beiscsi_attr_is_visible()`.
- Resource management: `beiscsi_get_cid()`, `beiscsi_put_cid()`, `beiscsi_free_ep()`.
- Offload parameter packing: `beiscsi_set_params_for_offld()`.

Dependencies:
- libiscsi/scsi_transport_iscsi APIs and netlink attribute parsing.
- Internal helpers from `be_iscsi.h`, plus management/offload routines declared elsewhere (`be_main.h`/`be_mgmt.h`).

Integration role:
- This is the bridge between Linux iSCSI transport operations and BE firmware control/data paths.
- It turns user/kernel transport actions into firmware-managed TCP/iSCSI endpoints and binds them to HBA queue resources.

Risks:
- CID allocation/freeing is manual ring bookkeeping; leaks or double-frees would block new connections.
- `beiscsi_conn_close()` retries invalidate/upload but eventually frees CID even if close failed, so FW/driver state could diverge under repeated failure.
- Interface config path silently treats some unsupported params as non-fatal (`-EPERM` normalized to success).
- Endpoint/connection cross-links (`ep->conn`, `conn_table`, `ep_array`) require careful ordering to avoid stale completion handling.

Study notes:
- Main connection path is `ep_connect -> open_conn (FW TCP open) -> session_create/conn_create -> conn_bind -> conn_start`.
- Network interface sysfs support is intentionally narrow: one iface, IPv4/IPv6 basics, VLAN, gateway, DHCP/static.
- Host state exposure depends on `phba->state` bits set by firmware async/event code in `be_cmds.c`.

## `sources/bpf-next/drivers/scsi/be2iscsi/be_iscsi.h`
Purpose: public internal header for the iSCSI-facing portion of the `be2iscsi` driver.

Important symbols/configuration:
- Declares interface lifecycle/config APIs, session/connection/endpoint operations, stats getter, and offload entry points.
- Pulls in `be_main.h` and `be_mgmt.h`, so this header sits above core HBA and management layers.

Dependencies:
- Depends on type definitions from the rest of the driver, especially `struct beiscsi_hba`, `struct beiscsi_conn`, and libiscsi-facing types.

Integration role:
- Provides the callable surface used by other driver units to register or invoke transport operations.

Risks:
- Minimal by itself; the main concern is that many declarations expose cross-module coupling to types defined elsewhere.

Study notes:
- Use this as the entry-point index for the iSCSI transport layer after reading `be_iscsi.c`.

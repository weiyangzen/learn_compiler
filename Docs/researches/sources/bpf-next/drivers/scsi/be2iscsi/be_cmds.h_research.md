# Research: sources/bpf-next/drivers/scsi/be2iscsi/be_cmds.h

Source group: `group-003180-a59c6526dedd`
Grouped report: `Docs/researches/groups/group-003180-a59c6526dedd_research.md`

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

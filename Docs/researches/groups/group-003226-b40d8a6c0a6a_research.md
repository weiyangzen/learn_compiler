## `sources/bpf-next/drivers/scsi/lpfc/lpfc_hw4.h`

Purpose: this is the SLI4/Gen6+ hardware contract header for the `lpfc` Fibre Channel/FCoE driver. It defines register offsets, queue entry layouts, mailbox command/response ABIs, work queue entry formats, async event payloads, transceiver/SFP diagnostic constants, and helper macros for extracting/inserting packed bitfields.

Important symbols/configuration:
- Bitfield helpers: `bf_get_be32`, `bf_get_le32`, `bf_get`, `bf_set_le32`, `bf_set`. The file relies heavily on `*_SHIFT`, `*_MASK`, `*_WORD` triplets embedded beside struct fields.
- Device/interface identity: `struct lpfc_sli_intf`, `struct lpfc_asic_id`, `LPFC_SLI_INTF_*`, `MAGIC_NUMBER_G6/G7/G7P/G8`.
- Queue/resource sizing: `LPFC_MAX_*_PAGE`, `SLI4_PAGE_SIZE`, queue contexts like `eq_context`, `cq_context`, `rq_context`, `mq_context`, `wq_context`.
- Queue entry ABIs: `struct lpfc_eqe`, `lpfc_cqe`, `lpfc_wcqe_complete`, `lpfc_wcqe_release`, `sli4_wcqe_xri_aborted`, `lpfc_rcqe`.
- Mailbox ABI: `struct mbox_header`, `union lpfc_sli4_cfg_shdr`, large opcode set `LPFC_MBOX_OPCODE_*`, and the top-level `struct lpfc_mqe` union that overlays many mailbox payload types.
- WQE ABI: `struct wqe_common`, specialized WQEs (`els_request64_wqe`, `fcp_iwrite64_wqe`, `fcp_iread64_wqe`, `fcp_trsp64_wqe`, `abort_cmd_wqe`, `cmf_sync_wqe`, etc.), plus `union lpfc_wqe` and `union lpfc_wqe128`.
- Capability/config discovery: `struct lpfc_sli4_parameters` and `struct lpfc_mbx_get_sli4_parameters`.
- Async/event payloads: `lpfc_mcqe`, `lpfc_acqe_link`, `lpfc_acqe_fip`, `lpfc_acqe_fc_la`, `lpfc_acqe_sli`, congestion/misconfiguration events.
- FC/FCoE optics and FPIN support: SFF-8472 offsets/constants, `user_eeprom`, RDF/FPIN request/response helpers, fallback defines for `ELS_DTAG_*`.

Dependencies:
- Includes FC UAPI headers: `<uapi/scsi/fc/fc_fs.h>` and `<uapi/scsi/fc/fc_els.h>`.
- Uses kernel types/macros not defined here: `u32`, `__le32`, `dma_addr_t`, `list_head`, `BIT0..BIT31`, endian conversion helpers, `true/false`.
- References many external protocol structs/types: `struct fcp_cmnd`, `struct fcp_rsp`, `struct fc_df_desc_fpin_reg_hdr`, `struct fc_els_rdf_hdr`, `struct fc_els_rdf_resp_hdr`.
- Some semantics explicitly depend on definitions in other lpfc headers, e.g. BG/DIF ops “in `lpfc_hw.h`”.

Integration role:
- This header is the central ABI description between the Linux driver and Broadcom/Emulex hardware/firmware.
- Driver code elsewhere will build mailbox/WQE payloads using these structs/macros, ring queue doorbells using the register definitions, decode CQEs/ACQEs, and interpret capability/resource descriptors.
- It also captures per-interface-family differences (`if_type` 0/2/6, versioned queue create payloads, embedded vs non-embedded mailboxes), so higher-level code can switch behavior without duplicating layouts.

Risks:
- Layout correctness is critical: almost every struct is a raw hardware image, so field size/order mistakes are ABI breakage.
- Endianness is a major hazard. The file mixes native, little-endian, and conditional bitfield layouts (`__BIG_ENDIAN_BITFIELD`), plus helper macros with/without byte swapping.
- Many macros are expression-style setters/getters without side-effect protection beyond parentheses; passing nontrivial expressions can be risky.
- Several fields intentionally overlap or change meaning by version/opcode, e.g. shared `word*` fields, versioned queue create requests, `wqe_common` overlaps (`wqe_wqes`/`wqe_wqid`).
- Flexible payload patterns are represented with fixed `[1]` arrays or unions (`sgl_pg_pairs[1]`, `page[1]`), so callers must size/allocate correctly.
- Numerous magic constants and firmware status codes are undocumented in-code beyond names; misinterpretation is easy during maintenance.

Study notes:
- Read this file as grouped protocols, not linearly: interface/registers, queue entries, mailbox commands, WQEs, async events, optics/FPIN.
- `struct lpfc_mqe` and `union lpfc_wqe` are the best indexes into the rest of the file because they show which payload structs are actually instantiated.
- Track versioning carefully: mailbox “version 0/1/2” and `if_type` differences change valid fields and doorbell/register placement.
- The `*_SHIFT/MASK/WORD` pattern is the core idiom; understanding it makes the rest of the header mechanically decodable.

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_ids.h`

Purpose: this file defines `lpfc_id_table[]`, the PCI device match table for the `lpfc` driver. It enumerates supported Emulex/Broadcom, ServerEngine, and ATTO-branded adapters so PCI core can bind the driver to matching hardware.

Important symbols/configuration:
- Sole exported data object: `const struct pci_device_id lpfc_id_table[]`.
- Uses vendor/device macros such as `PCI_VENDOR_ID_EMULEX`, `PCI_DEVICE_ID_LANCER_G8_FC`, `PCI_VENDOR_ID_SERVERENGINE`, `PCI_VENDOR_ID_ATTO`, plus subsystem-specific ATTO IDs.
- Most entries use `PCI_ANY_ID` for subsystem vendor/device; ATTO entries constrain both subsystem vendor and subsystem device, suggesting OEM-specific matching.

Dependencies:
- Includes `<linux/pci.h>` for `struct pci_device_id`, `PCI_ANY_ID`, and PCI matching infrastructure.
- Relies on many `PCI_DEVICE_ID_*` and `PCI_VENDOR_ID_*` macros that must be defined elsewhere in the driver or kernel headers.

Integration role:
- This table is typically referenced by the driver’s `pci_driver.id_table`.
- It defines the hardware support matrix across older Emulex chips (`VIPER` through `SAT`), PF/VF variants, later `LANCER` generations (`G6`, `G7`, `G7P`, `G8`), ServerEngine devices, and ATTO rebadged adapters.
- Because this is the driver’s probe gate, missing IDs prevent attach even if the rest of the driver supports the hardware.

Risks:
- Hardware enablement depends entirely on this table being current; new PCI IDs require explicit addition.
- `PCI_ANY_ID` on most entries is permissive and may intentionally accept all subsystem variants, while ATTO entries are narrower; inconsistent matching policy can affect OEM support.
- There is no per-entry driver data field here, so generation-specific behavior must be derived elsewhere from PCI IDs or later capability discovery.

Study notes:
- The table is ordered roughly by hardware family/history, which is useful for mapping product evolution.
- The presence of PF/VF entries aligns with SR-IOV and the virtualization/resource model exposed in `lpfc_hw4.h`.
- For code research, this file is the driver’s supported-device manifest rather than behavior-bearing logic.

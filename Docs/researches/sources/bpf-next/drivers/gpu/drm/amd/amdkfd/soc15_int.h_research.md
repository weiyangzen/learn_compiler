# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/soc15_int.h

Source group: `group-001373-00f96d5ec406`
Grouped report: `Docs/researches/groups/group-001373-00f96d5ec406_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/soc15_int.h`
Purpose: defines SOC15/SOC21 interrupt source IDs and extraction macros for interrupt-handler entries.

Important symbols/configuration:
- Source IDs such as `SOC15_INTSRC_VMC_FAULT`, `SOC15_INTSRC_SDMA_TRAP`, `SOC21_INTSRC_SDMA_ECC`.
- Field extractors: `SOC15_CLIENT_ID_FROM_IH_ENTRY`, `SOC15_SOURCE_ID_FROM_IH_ENTRY`, `SOC15_VMID_FROM_IH_ENTRY`, `SOC15_PASID_FROM_IH_ENTRY`, `SOC15_NODEID_FROM_IH_ENTRY`, and four context ID getters.

Dependencies:
- Depends on `soc15_ih_clientid.h` and `le32_to_cpu`.
- Assumes a specific interrupt ring entry layout indexed as `entry[0]`, `entry[3]`, `entry[4..7]`.

Integration role:
- Low-level binary-tooling header for decoding GPU interrupt payloads into VMID/PASID/node/context fields used by KFD fault and trap handlers.

Risks:
- These are raw bitfield macros with no type checking; any ring format change would silently misdecode data.
- The source IDs are hardware-generation-specific and easy to misuse outside their intended ASIC families.

Study notes:
- Treat this as format documentation for IH entries; useful when tracing VM fault routing into SVM recovery code.

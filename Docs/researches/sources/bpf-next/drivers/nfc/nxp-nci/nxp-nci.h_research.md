# Research: sources/bpf-next/drivers/nfc/nxp-nci/nxp-nci.h

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nxp-nci/nxp-nci.h`
- Purpose: shared declarations for the NXP NCI core, PHY contract, and firmware state.
- Important symbols/config: firmware framing constants (`NXP_NCI_FW_HDR_LEN`, `NXP_NCI_FW_CRC_LEN`, `NXP_NCI_FW_FRAME_LEN_MASK`), `enum nxp_nci_mode`, `struct nxp_nci_phy_ops`, `struct nxp_nci_fw_info`, `struct nxp_nci_info`.
- Dependencies: firmware API, NCI core, completions, mutexes.
- Integration role: ties `core.c`, `firmware.c`, and transport drivers together.
- Risks: protocol framing/endian expectations live in macros rather than typed fields, so misuse is easy outside the small call graph. `fw_info` stores raw pointers into firmware data and depends on serialized access by `info_lock` plus workqueue execution.
- Study notes: `max_payload` is transport-provided and directly shapes firmware chunk sizes.

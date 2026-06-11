# Research: sources/bpf-next/include/net/nfc/nci.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/nfc/nci.h`
- Purpose: protocol definition header for NCI wire format, constants, command/response/notification opcodes, and packed packet layouts.
- Important symbols: protocol constants (`NCI_STATUS_*`, RF tech/protocol/interface enums, packet header macros like `nci_mt`, `nci_opcode_pack`), packed command/response structs (`nci_core_reset_cmd`, `nci_rf_disc_cmd`, `nci_rf_intf_activated_ntf`, etc.).
- Dependencies: generic NFC constants from `net/nfc/nfc.h`; heavy use of packed structs, flexible arrays, endianness-qualified types.
- Integration role: forms the binary contract between the host stack and NFCC firmware/transport layers; higher-level NCI core code builds/parses these structures directly.
- Risks/study notes: strongly ABI-sensitive; duplicated `NCI_OP_CORE_RESET_NTF` define appears twice; variable-length payload structs require exact length handling and version-specific parsing, especially for NCI 2.x.

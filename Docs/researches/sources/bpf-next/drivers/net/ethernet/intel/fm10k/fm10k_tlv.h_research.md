# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_tlv.h

Source group: `group-002485-4cb571f2381f`
Grouped report: `Docs/researches/groups/group-002485-4cb571f2381f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_tlv.h`
- Declares the TLV wire format, attribute typing system, handler table shape, and convenience macros for encoding/decoding scalar types.
- Important symbols: header bitfield macros (`FM10K_TLV_*_SHIFT/MASK`), `FM10K_TLV_DWORD_LEN`, `FM10K_TLV_RESULTS_MAX`, `enum fm10k_tlv_type`, `struct fm10k_tlv_attr`, `struct fm10k_msg_data`.
- Dependencies: `fm10k_type.h` for integer/kernel types and forward declarations of `fm10k_hw` / mailbox structures.
- Integration role: this is the mailbox protocol foundation used by both PF and VF code; handler arrays in other files must match its expectations, especially sorted IDs and attribute descriptors.
- Risks: macros encode structural invariants into bit math; wrong length constants or unsorted handler/attribute arrays will cause parse failures or misdispatch. `FM10K_TLV_RESULTS_MAX` also caps attribute ID space observed by the parser.
- Study notes: the “message vs attribute” distinction is one flag bit in the common header; scalar put/get macros are thin wrappers over the generic value helpers, so signedness is protocol metadata rather than different storage logic.

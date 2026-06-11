# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/fw.h

Source group: `group-002602-fbda7b1666dd`
Grouped report: `Docs/researches/groups/group-002602-fbda7b1666dd_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/fw.h`
- Purpose: firmware-facing BPF ABI definitions: capability TLVs and control-message wire formats.
- Important symbols/config:
  - Driver-stable register type constants (`NFP_BPF_SCALAR_VALUE`, `NFP_BPF_MAP_VALUE`, etc.) decouple firmware ABI from kernel-internal `enum bpf_reg_type`.
  - `enum bpf_cap_tlv_type` identifies capability records discovered at runtime.
  - `struct nfp_bpf_cap_tlv_*` defines TLV payloads for helper addresses, `adjust_head`, and map limits.
  - Fixed ABIv2 map element sizing constants: `CMSG_MAP_KEY_LW` and `CMSG_MAP_VALUE_LW`.
  - `struct cmsg_req_*` / `cmsg_reply_*` and `struct cmsg_bpf_event` define the BPF control/event protocol.
- Dependencies: Linux integer types, bitops, and CCM header definition.
- Integration role: shared ABI surface between host driver and firmware; `main.c` parses the capability TLVs and `cmsg.c` serializes/deserializes the map/event messages.
- Risks:
  - ABI versioning matters: older firmware uses fixed key/value slots, newer paths allow runtime sizes.
  - `data[]` trailing arrays make message length validation mandatory; callers do perform that validation.
- Study notes: this file is the best starting point for understanding host/firmware contract boundaries before reading higher-level BPF logic.

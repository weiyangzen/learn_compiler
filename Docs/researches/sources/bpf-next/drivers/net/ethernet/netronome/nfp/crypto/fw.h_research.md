# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/crypto/fw.h

Source group: `group-002603-f7936d0db093`
Grouped report: `Docs/researches/groups/group-002603-f7936d0db093_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/crypto/fw.h`
- Purpose: firmware message layout definitions for NFP crypto CCM commands/replies.
- Important symbols/configuration:
  - TLS opcodes: `NFP_NET_CRYPTO_OP_TLS_1_2_AES_GCM_128_ENC/DEC`.
  - Request/reply structs: `nfp_crypto_req_reset`, `nfp_crypto_req_add_*`, `nfp_crypto_req_del`, `nfp_crypto_req_update`, `nfp_crypto_reply_simple`, `nfp_crypto_reply_add`.
  - `NFP_NET_TLS_IPVER`/`NFP_NET_TLS_VLAN` bitfields pack L3 version and VLAN into `ipver_vlan`.
  - `struct_group_tagged(...)` plus `static_assert` protect the variable-length add-request front layout.
- Dependencies:
  - Includes `../ccm.h` for `struct nfp_ccm_hdr`.
  - Uses endian annotations and kernel bitfield helpers/macros.
- Integration role:
  - Wire-format ABI between driver and firmware for TLS add/delete/update/reset and RX resync indication.
  - Used directly by `tls.c`.
- Risks:
  - These structs are firmware ABI; field order, packing, and endianness must not drift.
  - `l3_addrs[]` variable payload means callers must choose v4/v6 container struct correctly.
- Study notes:
  - `nfp_crypto_req_add_front` + `nfp_crypto_req_add_back` is the central template; `*_v4` and `*_v6` only differ in address payload.

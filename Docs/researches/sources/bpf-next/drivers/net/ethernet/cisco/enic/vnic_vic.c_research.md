# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_vic.c

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_vic.c`
Purpose: helpers for constructing VIC provisioning-info blobs with TLVs.
Important symbols/configuration: `vic_provinfo_alloc()` allocates and seeds OUI/type/length. `vic_provinfo_add_tlv()` appends TLVs in network byte order, bounds-checks against `VIC_PROVINFO_MAX_TLV_DATA`, and uses `unsafe_memcpy()` for the flexible-array payload. `vic_provinfo_size()` computes total serialized size.
Dependencies/integration: relies on structures/constants from `vnic_vic.h`; intended for provisioning commands such as `CMD_INIT_PROV_INFO2`.
Risks: callers must supply already-correct value byte order/format for TLV payloads. The max-size calculation is strict; overflow returns `-ENOMEM`.
Study notes: small utility layer, but it encodes an on-the-wire control structure rather than a kernel-internal format.

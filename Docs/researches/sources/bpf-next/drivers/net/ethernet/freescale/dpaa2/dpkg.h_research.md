# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpkg.h

Source group: `group-002451-64da622d4a9e`
Grouped report: `Docs/researches/groups/group-002451-64da622d4a9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpkg.h`
- Purpose: declarative key-generator schema used to describe packet-field extraction rules for distribution, QoS, and flow-steering programming.
- Important symbols/configuration: `DPKG_NUM_OF_MASKS`, `DPKG_MAX_NUM_OF_EXTRACTS`, `enum dpkg_extract_type`, `enum dpkg_extract_from_hdr_type`, the large `NH_FLD_*` field-bit namespace, `enum net_prot`, and the payload structs `dpkg_extract` / `dpkg_profile_cfg`.
- Dependencies: only basic Linux types; this header is intended to be consumed by MC client code such as `dpni_prepare_key_cfg()`.
- Integration role: it provides the generic, firmware-facing description of classification keys that higher layers populate before `dpni.c` serializes them into the MC-specific DMA buffer format.
- Risks/study notes: this is effectively an ABI contract encoded in C constants, so field IDs, header indices, and mask counts must match firmware expectations exactly; the fixed-size arrays mean callers must police `num_extracts` and per-extract mask usage carefully.

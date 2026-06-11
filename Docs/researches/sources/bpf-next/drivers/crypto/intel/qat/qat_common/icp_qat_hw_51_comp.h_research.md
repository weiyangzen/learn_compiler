# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw_51_comp.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw_51_comp.h`
Generation-5.1 compression/decompression CSR builder helpers. It mirrors the 2.0 helper style with typed config structs and inline packing functions, but without `swab32()` and with newer field definitions.

Its role is to adapt software configuration to the 5.1 hardware register format. Study note: only a subset of available 5.1 fields are wrapped into helper structs here; callers needing SOM/skip-hash/bypass/ZSTD-frame knobs would need additional handling.

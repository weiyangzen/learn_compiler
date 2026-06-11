# Research: sources/bpf-next/include/soc/qcom/ice.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/qcom/ice.h`
- Purpose: public API for Qualcomm Inline Crypto Engine integration.
- Important symbols: lifecycle calls `qcom_ice_enable/resume/suspend`, key programming and eviction, key wrapping helpers (`generate`, `prepare`, `import`), software-secret derivation, and `devm_of_qcom_ice_get`.
- Dependencies: `<linux/blk-crypto.h>` and `<linux/types.h>`; uses `struct device` via prototype without direct include here.
- Integration role: abstraction layer for storage drivers that want hardware inline encryption without knowing ICE internals.
- Risks: cryptographic buffer sizes are fixed by blk-crypto constants; callers must use exact sizing and supported key types. The opaque `struct qcom_ice` keeps internals hidden but makes lifetime management entirely API-driven.
- Study notes: the API separates wrapped-key lifecycle from slot programming; that distinction is important when tracing storage-driver integrations.

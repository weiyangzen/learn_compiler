# Research: sources/bpf-next/drivers/soc/qcom/ice.c

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/qcom/ice.c`
- Purpose: Qualcomm Inline Crypto Engine support library/driver, including optional Hardware Key Manager (HWKM) mode for wrapped keys.
- Important symbols: `struct qcom_ice`, register definitions for ICE and HWKM, exported APIs `qcom_ice_enable()`, `qcom_ice_resume()/suspend()`, `qcom_ice_program_key()`, `qcom_ice_evict_key()`, key-wrapping helpers, and `devm_of_qcom_ice_get()`.
- Dependencies/integration: depends on Qualcomm SCM firmware calls, clocks, MMIO, DT either via legacy consumer-local `ice` resources or `qcom,ice` phandle to a dedicated ICE node. Storage drivers are expected to consume this library and advertise the returned supported key type.
- Risks: raw-key vs wrapped-key mode is a global policy controlled by module parameter `qcom_ice.use_wrapped_keys`; callers must align their blk-crypto capabilities with that choice. HWKM support is gated by both ICE version and SCM capability, and resume must reinitialize HWKM state before key operations.
- Study notes: ICE v3/v4 only are accepted here. Wrapped-key programming goes through SCM and then enables the slot via `CRYPTOCFG`, while raw-key programming byte-swaps words to big endian before SCM submission.

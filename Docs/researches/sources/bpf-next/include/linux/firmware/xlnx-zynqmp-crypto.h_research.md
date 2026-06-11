# Research: sources/bpf-next/include/linux/firmware/xlnx-zynqmp-crypto.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/firmware/xlnx-zynqmp-crypto.h`
- Purpose: crypto/secure firmware API declarations for ZynqMP and Versal secure services, especially AES/SHA and feature-mapped device data.
- Important symbols/config:
  - `struct xlnx_feature` describes family/feature mapping.
  - XilSecure API IDs `XSECURE_API_AES_*`.
  - Functions for ZynqMP AES/SHA and Versal AES key/init/update/final operations.
  - `CONFIG_ZYNQMP_FIRMWARE` gating with `-ENODEV`/`ERR_PTR(-ENODEV)` stubs.
- Dependencies: implicitly relies on kernel integer and error macros via inclusion context; most users will include through `xlnx-zynqmp.h`.
- Integration role: specialized extension header for secure operations beyond generic PM control.
- Risks: firmware crypto interfaces are low-level and address-based (`u64 address`/parameter blocks), so caller memory layout must exactly match firmware ABI.
- Study notes: `xlnx_get_crypto_dev_data()` hints at per-family capability tables rather than a single fixed feature set.

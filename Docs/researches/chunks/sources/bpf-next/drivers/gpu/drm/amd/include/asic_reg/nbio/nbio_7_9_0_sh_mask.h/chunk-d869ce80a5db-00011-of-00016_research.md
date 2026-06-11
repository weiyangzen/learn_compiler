## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.9.0 register bitfield mask/shift header. The visible content defines C preprocessor constants for RAS/parity error status, parity counters, severity controls, scratch registers, and action controls. It contains no functions or types, only `#define` macros mapping register fields to bit shifts and masks.

Important visible symbol families:

- `PARITY_ERROR_STATUS_UNCORR_GRP14` through `GRP16`: 32 one-bit `ParityErrDetected_IdN` fields per group, with shifts `0x0` through `0x1f` and masks `0x00000001L` through `0x80000000L`.
- `PARITY_ERROR_STATUS_CORR_GRP0` through `GRP7`, `GRP10` through `GRP17`: same 32-bit-per-group corrected parity status layout.
- `PARITY_COUNTER_CORR_GRP*` and `PARITY_COUNTER_UCP_GRP*`: expose `ThresholdCounter` at bits `0:15` via `0x0000FFFFL`, plus `ResetEn` at bit `31` via `0x80000000L`.
- `PARITY_ERROR_STATUS_UCP_GRP0` through at least `GRP12`: same 32 individual parity-detected bits, likely for UCP-class parity status.
- `MISC_SEVERITY_CONTROL`: severity fields `ErrEventErrSev` at bits `4:5` and `PcieParityErrSev` at bits `6:7`.
- `MISC_RAS_CONTROL`: control bits for NMI/SCI/SMI, sync flood, interrupt/link-disable outputs, and sideband/link behavior.
- `RAS_SCRATCH_0` / `RAS_SCRATCH_1`: full 32-bit scratch fields.
- `*_ACTION_CONTROL`: repeated action-control layout for error classes such as `ErrEvent`, `ParitySerr`, `ParityFatal`, `ParityNonFatal`, `ParityCorr`, and PCIe port A/B fatal/nonfatal/corrected/parity/SERR events. These share fields `APML_ERR_En`, `IntrGenSel`, `LinkDis_En`, and `SyncFlood_En`.

Dependencies are implicit: this header is meant to be included by AMDGPU NBIO/RAS/PCIe handling code that already knows the corresponding register addresses, likely from a companion offset header. The macros provide ABI-relevant hardware bit encodings used when reading, masking, testing, or composing MMIO register values.

Integration role: code using this header can avoid hard-coded bit constants while decoding parity status registers, configuring corrected-error counters, setting severity policy, and choosing hardware responses such as interrupt generation, link disable, sync flood, APML reporting, SCI/SMI/NMI signaling, or scratch-register storage.

Risks and caveats:

- The chunk starts mid-definition (`TUS_UNCORR_GRP14...`) and ends truncated at `#defin`, so the surrounding header guard, earlier groups, later PCIe action-control macros, and includes are not visible.
- The macro volume is highly repetitive; copy-generation mistakes would be hard to spot manually. Missing groups are visible in numbering, e.g. corrected/UCP groups jump from `GRP7` to `GRP10`, but this may match hardware rather than an omission.
- All masks use `L` suffix; consumers should ensure arithmetic is performed in an unsigned-width-safe way when manipulating bit 31.
- These constants encode hardware contracts. Any mismatch with silicon documentation or register offsets would cause silent misconfiguration or incorrect RAS reporting.

Study notes: read these macros as register schema, not algorithmic code. The dominant pattern is “one error source per bit” for status registers, plus compact control registers where fields are shared across many event classes. For compiler or binary-tooling study, this file is useful as an example of generated C macro metadata that downstream code expands at compile time into immediate constants for MMIO bit operations.

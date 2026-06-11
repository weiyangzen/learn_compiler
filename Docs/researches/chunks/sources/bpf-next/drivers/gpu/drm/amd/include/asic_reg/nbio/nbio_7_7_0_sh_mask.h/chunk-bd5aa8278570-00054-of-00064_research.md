## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

Partial view of a register-field definition header for AMD NBIO 7.7.0 PCIe/BIF blocks. This chunk is entirely preprocessor metadata: for each register field it provides paired `__SHIFT` and `__MASK` macros used by low-level driver code to pack/unpack MMIO/config-space values. There is no executable logic here; the file’s purpose is to make register programming code readable and consistent.

Important visible symbol families:
- `BIFPLR4_2_*`: a large PCIe capability/configuration surface for one port/function, covering device/link/slot/root capability and control registers, MSI, SSID, VC, AER, ACS, multicast, L1 PM substates, DPC, ESM, and Gen4/Gen5-era link capability/status (`*_16GT`, `*_32GT`).
- `BIFPLR[0-4]_3_*`: repeated bridge/config decode blocks for multiple instances, with bus-number, I/O base/limit, memory/prefetch windows, slot capability/control/status, and SSID fields.
- Repeated patterns like `*_STATUS`, `*_CNTL`, `*_CAP`, `*_CAP_LIST`, `*_ENH_CAP_LIST`, `*_HDR_LOG*`, `*_PREFIX_LOG*` indicate this header mirrors PCIe config and extended capability layout closely.

Dependencies and integration role:
- This header depends only on the C preprocessor; consumers elsewhere must provide register addresses and read/modify/write helpers.
- The intended usage is typical bitfield composition: `(value << FIELD__SHIFT) & FIELD__MASK`, or extraction via `(reg & FIELD__MASK) >> FIELD__SHIFT`.
- It likely sits under the AMDGPU NBIO register-definition layer and is consumed by hardware-init, link-management, hotplug, error-reporting, and PCIe feature-control code for this ASIC generation.

Risks:
- No type safety or semantic guardrails: mixing the wrong `*_SHIFT`/`*_MASK` pair or the wrong replicated block (`BIFPLR0_3` vs `BIFPLR4_2`) will silently produce bad register programming.
- Many `RESERVED` fields are exposed; writers must preserve/reset them correctly.
- The file is highly repetitive, so maintenance errors are likely if edited manually.
- Width/sign assumptions matter: masks use `L` suffixed literals, so callers must avoid truncation when composing wider values.

Study notes:
- Read this as a hardware schema, not driver logic.
- Group fields by PCIe feature area first: base capability, AER, VC, ACS, MC, L1 PM, DPC, ESM, lane equalization.
- Track instance suffixes carefully: `_2` and `_3` blocks represent different register groups/instances, not interchangeable aliases.
- For downstream code review, focus on whether callers preserve reserved bits and use the exact matching `SHIFT`/`MASK` macros for each register field.

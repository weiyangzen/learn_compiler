## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for PCI/PCIe configuration-space blocks under NBIF/BIF config decode paths. The visible portion starts mid-definition for `BIF_CFG_DEV0_EPF7_COMMAND` and then covers the tail of `DEV0_EPF7`, followed by a large `DEV1_EPF0` address block.

Important symbols are all preprocessor constants following the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The fields describe standard and extended PCIe capability registers: vendor/device IDs, command/status, class/revision, BARs, ROM base, capability list pointers, MSI/MSI-X, power management, PCIe device/link capabilities, AER error status/mask/severity, ACS, PASID, ARI, LTR, DPA, VC, secondary PCIe capabilities, 8GT/16GT equalization, data link feature, and lane margining controls/status.

The `BIF_CFG_DEV0_EPF7_*` portion includes PCIe BAR enhanced capability, power budget, DPA, ACS, PASID, ARI, and reset timing registers. The `BIF_CFG_DEV1_EPF0_*` block repeats common endpoint configuration definitions and adds more advanced capability groups: virtual channel resources, secondary PCIe lane equalization controls for lanes 0-15, LTR, DLF, 16GT PHY/equalization/parity status, and margining lane controls/status.

Dependencies are implicit: this header provides numeric constants only and has no functions, structs, includes, or compile-time logic in the visible chunk. Consumers are expected to combine these masks/shifts with register read/write helpers elsewhere in the AMDGPU driver. The `L` suffix on masks means the constants are long integer literals, relevant for C integer promotion and register-width assumptions.

Integration role: this file is ABI/hardware-interface glue between AMDGPU driver code and ASIC-specific NBIO 7.11.0 register layout. Correctness depends on exact bit positions matching hardware documentation/generated register databases. These definitions likely feed macros that extract, set, or clear fields in MMIO/config-space values.

Risks and pitfalls:

- The chunk is partial: it begins after a truncated line and ends mid-definition for `BIF_CFG_DEV1_EPF0_LANE_3_MARGINING_LANE_STATUS`, so file-level guards, provenance comments, and later fields are unavailable.
- Many registers are repeated across device/function blocks with nearly identical layouts; copy/paste or generator mistakes would be hard to spot manually.
- Several fields are control bits for PCIe link training, FLR, power management, ACS/PASID/ARI, MSI/MSI-X, AER, and lane margining; misuse by callers can affect device reset, interrupt delivery, isolation, or link stability.
- Masks with full-width values such as `0xFFFFFFFFL` should be handled with the driver’s expected register width; avoid signed/width-sensitive arithmetic.
- Field names ending in `_MASK_MASK` are not typos in this style: they represent a field named `*_MASK` inside an error-mask register.

Study notes: read this as a hardware register map, not hand-written driver logic. The useful mental model is “register namespace + field name + bit location.” Pair each `_SHIFT` with its `_MASK`; callers should mask before shifting and preserve unrelated bits on writes. For understanding behavior, group fields by PCIe capability: base config, PM, PCIe device/link, MSI/MSI-X, AER, BAR sizing, power budgeting, DPA, ACS/PASID/ARI/LTR, link equalization, and margining.

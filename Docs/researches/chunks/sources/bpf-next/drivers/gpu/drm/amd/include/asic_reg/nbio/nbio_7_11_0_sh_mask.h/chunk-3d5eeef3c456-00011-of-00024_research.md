## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

Partial view of a large AMDGPU NBIO 7.11.0 ASIC register shift/mask header. This chunk contains C preprocessor definitions only: no functions, structs, includes, or executable logic are visible. It begins and ends mid-file, so it is not independently complete.

Purpose: provide bitfield `__SHIFT` and `__MASK` constants for NBIO/BIF PCI and PCIe configuration registers. These macros let driver code extract, test, or compose register fields by applying a mask and shift to 16-bit or 32-bit register values.

Important symbol families visible:

- `BIF_CFG_DEV0_RC0_*`: PCI/PCIe configuration fields for a `DEV0_RC0` block. Covered areas include command/status, bridge bus numbers, IO/memory base/limit windows, power management, PCIe capability registers, link/slot/root control, MSI, vendor-specific capabilities, virtual channels, device serial number, AER, ACS, data link features, 16GT PHY/equalization, lane margining, and reset timing reporting.
- `BIF_CFG_DEV0_EPF0_0_*`: similar definitions for address block `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, including endpoint-style PCI config fields, BARs, adapter/subsystem IDs, MSI/MSI-X, PCIe capabilities, VC, serial number, AER, and BAR capability/control fields.
- Repeated per-lane groups exist for lanes `0..15`, including 8GT equalization, 16GT equalization, and margining control/status fields.
- Common convention: each register field has `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Full-register fields use masks such as `0xFFFFFFFFL`; narrow fields use bit-range masks such as `0x00000E00L`.

Dependencies and integration role: this header is intended to be consumed by AMDGPU low-level register access code together with companion register offset/index headers. The code using it likely reads or writes MMIO/config-space registers and uses these constants for portable bit manipulation across generated ASIC definitions. No direct dependency is visible in the chunk beyond the C preprocessor.

Configuration/ABI relevance: the file encodes hardware ABI details. Values such as PCI command bits, PCIe link capabilities, AER status/mask/severity bits, MSI/MSI-X table fields, BAR sizing fields, ACS controls, DLF support, and 16GT equalization/margining fields must match the hardware register specification exactly. Changing a mask or shift can silently corrupt hardware programming or diagnostic interpretation.

Risks:

- The chunk starts with a truncated macro line and ends mid-definition, so this excerpt alone cannot be parsed as a standalone header.
- The `L` suffix on constants such as `0xFFFFFFFFL` relies on C integer width/sign rules; users should treat these as generated kernel-style register constants and avoid ad hoc casts that could sign-extend unexpectedly.
- Many fields named `*_MASK` are themselves inside registers ending in `_ERR_MASK`, producing macros like `...__DLP_ERR_MASK_MASK`; this is expected from the naming scheme but easy to misread.
- Reserved fields are defined with masks, but their presence does not mean software should write arbitrary values to them.
- The repeated lane definitions are highly regular; any manual edit risks one-lane drift from the generated pattern.

Study notes: read this as a map from hardware documentation to C macros, not as logic. For any consumer code, verify which address block is being accessed (`RC0` vs `EPF0_0`) before reusing a field name, because many fields have identical semantics but distinct macro prefixes. Use mask and shift as a pair when extracting multi-bit fields; use masks alone only for boolean bit tests or clear/set operations where the surrounding code already preserves unrelated bits.

# Chunk Research: chunk_7eb82ad4edd8_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 24309-26655

## Scope

This chunk is a generated-style C preprocessor register-offset slice for AMD NBIO 7.7.0 BIF/PCIe configuration space. It contains only `#define` constants and address-block comments: no functions, structs, enums, runtime statements, or include-guard boundaries are visible in this range.

The range defines 1,163 register-offset macros, each normally paired with a `<macro>_BASE_IDX` macro set to `5`. The constants use the `regBIF_CFG_...` naming convention and expose PCI/PCIe configuration register offsets for root-complex and endpoint-function address blocks.

## APIs And Data Defined

The chunk starts in the middle of the `DEV0_RC1` root-complex block and then defines several complete or partial address blocks:

- Lines 24309-24534: continuation of `DEV0_RC1`, covering PCIe virtual channel registers, device serial number, AER status/masks/logging, secondary PCIe capability registers, lane equalization, ACS, data link feature, 16 GT/s PHY capability/control/status, and per-lane margining control/status through lane 15.
- Lines 24538-24908: complete `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` block, base address `0xfffe00042000`, with `regBIF_CFG_DEV1_RC1_*` macros from `VENDOR_ID` at `0x3fff7bfd0800` through lane 15 margining status at `0x3fff7bfd0925`.
- Lines 24912-25282: complete `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` block, base address `0xfffe00043000`, with `regBIF_CFG_DEV2_RC1_*` macros from `VENDOR_ID` at `0x3fff7bfd0c00` through lane 15 margining status at `0x3fff7bfd0d25`.
- Lines 25286-25982: complete `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` block, base address `0xfffe12100000`, with `regBIF_CFG_DEV0_EPF0_1_*` endpoint-function macros from standard PCI config space through extended PCIe, ATS/PASID/PRI, SR-IOV, resizable BAR, TPH, and GPU IOV/vendor-specific scheduling/framebuffer registers.
- Lines 25986-26498: complete `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` block, base address `0xfffe12101000`, with `regBIF_CFG_DEV0_EPF1_1_*` endpoint-function macros from standard PCI config space through PCIe AER, BAR, latency tolerance reporting, L1 PM substates, PASID, and VF resizable BAR registers.
- Lines 26502-26655: beginning of `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` block, base address `0xfffe12102000`, with `regBIF_CFG_DEV0_EPF2_1_*` macros from standard PCI config space through MSI/MSI-X, SATA capability/IDP, vendor-specific PCIe capability, and the first AER uncorrectable error severity register.

The root-complex blocks expose bridge-oriented PCI configuration registers such as bus numbering, I/O and memory windows, slot/root capabilities, power management, MSI, vendor-specific capability, PCIe virtual channels, AER root error reporting, lane equalization, ACS, data link feature, 16 GT/s link state, and margining. The endpoint-function blocks expose endpoint-oriented BARs, MSI/MSI-X, PCIe capabilities, AER endpoint logs, SR-IOV/VF resources, PASID/PRI/ATS features, and vendor/GPU IOV state.

## Control Flow

There is no local runtime control flow. These macros participate in control flow only when included by NBIO driver code that chooses a register and calls AMDGPU register access helpers.

Typical consuming flow is:

1. NBIO implementation code includes `nbio_7_7_0_offset.h` for register offsets and `nbio_7_7_0_sh_mask.h` for field masks/shifts.
2. Driver code selects a `regBIF_CFG_*` address macro and its matching `_BASE_IDX` macro.
3. Register helper code uses the base index plus offset to read, write, or modify PCIe/NBIO hardware state.

Because this chunk is address data only, no branches, loops, locking, allocation, or error paths are defined here.

## State And Data Effects

The file itself has no mutable C state and performs no reads or writes. Its constants describe externally mutable hardware state in NBIO PCIe/BIF configuration space:

- `DEV*_RC1` registers represent root-complex/bridge configuration, link capabilities, slot/root status, AER root reporting, virtual channels, lane equalization, ACS, 16 GT/s link controls, and lane margining.
- `DEV0_EPF*_1` registers represent endpoint function configuration including identity/class registers, command/status, BARs, capabilities, MSI/MSI-X, AER, resizable BARs, SR-IOV/VF resources, PASID/PRI/ATS, LTR/L1 PM substates, TPH, SATA capability fields, and vendor-specific GPU IOV windows.
- Multiple logical register names intentionally share the same 32-bit offset where PCI config-space fields occupy different bit ranges in one dword, such as `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, MSI data variants, control/status pairs, lane equalization pairs, and margining control/status pairs.

The dominant invariant is exact numeric fidelity. A wrong offset or base index would compile cleanly but direct consumers to the wrong hardware dword.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes `nbio/nbio_7_7_0_offset.h` and the matching `nbio/nbio_7_7_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h` supplies bitfield masks and shifts for the register offsets named here.
- AMDGPU register access helpers outside this header interpret the `_BASE_IDX` value and offset constants when accessing NBIO MMIO/register spaces.
- Similar generated offset headers exist for other NBIO versions, but the `nbio_7_7_0` values are ASIC-specific and should not be inferred from other generations.

## Risks And Invariants

- Macro names are part of the C API. Token-pasting or generated register tables may rely on the exact `regBIF_CFG_DEV...` spelling and `_BASE_IDX` suffix.
- Every visible `_BASE_IDX` macro in this chunk is `5`; a different value would likely target a different register aperture.
- Shared offsets are expected for sub-dword PCI config fields. Duplicate numeric values are not automatically errors, but consumers must pair these offsets with the matching mask definitions from `nbio_7_7_0_sh_mask.h`.
- Repeated lane blocks must remain aligned. Equalization and margining macros for lanes 0-15 share packed dwords in predictable groups, so an off-by-one lane suffix can silently affect the wrong physical lane.
- The root-complex `DEV1_RC1` and `DEV2_RC1` blocks are structurally parallel with different offset ranges. Copy/paste drift between them would be hard to catch at compile time.
- Endpoint-function blocks differ in capability coverage. `EPF0` includes a much larger GPU IOV/vendor-specific surface than `EPF1`, and this chunk only includes the beginning of `EPF2`; code must not assume all endpoint functions have identical macro sets within this slice.
- This file appears generated from an ASIC register database. Manual edits risk desynchronizing offsets from hardware documentation and from the matching mask header.

## Unresolved Cross-Chunk References

- Lines before 24309 contain the beginning of the `DEV0_RC1` block, including standard PCI/PCIe config registers, MSI setup, SSID, MSI map, and the first virtual-channel capability macro whose `_BASE_IDX` appears at line 24309.
- Lines after 26655 continue the `DEV0_EPF2_1` block beyond AER uncorrectable error severity into the rest of AER logging and later endpoint capabilities.
- The header include guard, file-level generation context, earlier address blocks, later address blocks, and closing `#endif` are outside this chunk.
- Bitfield meanings for all visible register names are unresolved here and must be read from `nbio_7_7_0_sh_mask.h` or hardware documentation.
- Runtime access paths are outside this header. This chunk shows the exported macro surface but not which of these root-complex or endpoint-function registers are read or written by `nbio_v7_7.c` or other AMDGPU code.

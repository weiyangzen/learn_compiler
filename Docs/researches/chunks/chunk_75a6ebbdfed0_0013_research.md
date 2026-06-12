# Chunk Research: chunk_75a6ebbdfed0_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 29903-32341

## Scope

This chunk is a middle slice of the generated NBIO 7.9.0 shift/mask header. It contains preprocessor constants for register bit positions and bit masks, not executable code. The slice starts at `BIF_CFG_DEV0_RC_PCIE_ACS_ENH_CAP_LIST` and ends exactly after `BIF_CFG_DEV0_EPF0_VF2_MSIX_TABLE__MSIX_TABLE_OFFSET_MASK`.

The visible content covers root-complex PCIe capability fields, 16 GT/s and 32 GT/s link/equalization/margining fields, then PCI configuration-space field definitions for EPF0 virtual functions VF0, VF1, and the beginning of VF2. There are 2,146 `#define` lines and 287 comment block markers in the requested range, including three `addressBlock` markers for VF0, VF1, and VF2.

## APIs And Data Defined

- The API surface is generated C preprocessor macros named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The `__SHIFT` macros give the least-significant bit position for a field; the `_MASK` macros give the field bit mask with an `L` integer suffix.
- The root-complex section defines PCIe ACS, Data Link Feature, 16 GT/s PHY/link status/equalization, margining, and 32 GT/s link capability/control/status fields.
- The per-lane 16 GT/s equalization controls define DSP/USP TX preset fields for lanes 0-15.
- The margining section defines port readiness/capability plus lane control/status pairs for lanes 0-15. Each lane has receiver number, margin type, usage model, and payload fields.
- The VF0 and VF1 address blocks each define the full visible PCI configuration layout in this chunk: vendor/device IDs, command/status, class/revision/header/BIST, BARs, ROM, capability pointers, PCIe capability/device/link cap-control-status, PCIe capability 2/link capability 2/control 2/status 2, MSI, MSI-X, vendor-specific enhanced capability, AER, ATS, and ARI fields.
- The VF2 address block begins at line 31876 and is visible through MSI-X table fields at line 32341. It includes the same base PCI, PCIe, MSI, and MSI-X fields as VF0/VF1 up to `MSIX_TABLE`, but its later MSI-X PBA, vendor-specific, AER, ATS, and ARI blocks are outside this chunk.
- Repeated capability-list blocks use the common enhanced-capability shape: `CAP_ID`, `CAP_VER`, and `NEXT_PTR`.
- Repeated MSI/MSI-X blocks expose control flags, 32-bit and 64-bit message address/data/mask/pending fields, table BAR indicator, and table/PBA offsets.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants to code that includes `nbio_7_9_0_sh_mask.h`.

The typical consuming flow is:

1. NBIO v7.9 code includes `nbio_7_9_0_offset.h` for register addresses and this file for field masks/shifts.
2. Driver code reads or writes an NBIO/PCIe register through AMDGPU MMIO/config helpers.
3. Token-pasted register field macros or direct macro names select the field mask and shift.
4. The consumer masks, extracts, inserts, or updates a field in a 16-bit or 32-bit register value.

This chunk can therefore alter driver behavior indirectly. An incorrect field position or mask can make later code program the wrong PCIe capability bit, misread a status bit, or preserve/clear the wrong bits during a read-modify-write operation.

## State And Data Effects

- The chunk itself has no mutable state, memory access, function calls, or side effects.
- Its constants describe hardware state layout for NBIO PCIe root-complex and endpoint virtual-function configuration registers.
- Fields in this range map to PCIe access control state, P2P redirection/egress behavior, data-link feature negotiation, link equalization and parity status, PCIe lane margining control/status, 32 GT/s link behavior, PCI command/status bits, BAR and ROM aperture decode fields, MSI/MSI-X interrupt programming, AER status/mask/severity/logging, ATS enablement, and ARI function-group controls.
- VF0 and VF1 have complete visible state layouts for the PCIe capability sets in this chunk. VF2 is only partially represented because the range ends before the rest of its PCIe extended capability blocks.
- Many fields are status or capability bits and should normally be read or advertised; others are enable/control fields that consumers may write, such as ACS controls, PCI command bits, device/link control, MSI/MSI-X enable bits, AER masks, ATS control, and ARI control.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`; this chunk supplies field definitions but not register addresses.
- Direct includes of this shift/mask header are visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`.
- NBIO v7.9 dispatch is wired through `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_discovery.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.h`, and RAS NBIO v7.9 registration code.
- Consumers depend on AMDGPU register access helpers and macro conventions from the surrounding driver, including token-pasting patterns that expect exact generated register and field names.
- The field semantics align with PCI/PCIe configuration-space concepts: ACS, DLF, link equalization, lane margining, MSI, MSI-X, AER, ATS, and ARI. The header does not define the PCIe protocol meanings beyond the field names and bit layouts.
- Neighbor NBIO generated headers such as `nbio_7_7_0_sh_mask.h` and `nbio_7_11_0_sh_mask.h` contain similar field families, but this file is the NBIO 7.9.0 ASIC contract.

## Risks And Invariants

- Generated macro names are part of the API. Renaming `BIF_CFG_DEV0_EPF0_VF*_...` or changing the double-underscore field convention can break token-pasting users even if numeric values are unchanged.
- Shift/mask pairs must agree. A field mask that does not align with its shift can corrupt read-modify-write operations or cause extracted values to be wrong.
- Width matters across 16-bit and 32-bit PCI config registers. Several masks are 16-bit shaped, while BARs, logs, pending bits, table offsets, and error masks are 32-bit shaped.
- Repeated lane and VF blocks should remain structurally consistent. A copy/paste error in only one lane or VF may compile cleanly but target the wrong lane, VF, or PCIe capability bit.
- Some duplicated-looking names are intentional PCIe patterns. For example status, mask, and severity AER registers reuse the same bit positions but have different write/read semantics in consumers.
- Control fields can be security or routing sensitive. ACS, ARI, ATS, atomic operation, IDO, relaxed ordering, MSI/MSI-X, and BAR/ROM decode fields should not be altered casually.
- The range boundary at line 32341 is a real partial-block boundary for VF2. Chunk-local completeness checks must not assume VF2 has only the visible MSI-X table fields.
- This is a generated header with no include guard boundary in the chunk. It is not a standalone compilable unit.

## Unresolved Cross-Chunk References

- Lines before 29903 contain the preceding root-complex PCIe 8 GT/s lane equalization blocks; this chunk starts immediately after lane 15 of that earlier family.
- Lines after 32341 contain `BIF_CFG_DEV0_EPF0_VF2_MSIX_PBA`, VF2 vendor-specific enhanced capability, VF2 AER, VF2 ATS, VF2 ARI, and likely later VF/address blocks.
- Absolute register addresses for every field in this chunk require `nbio_7_9_0_offset.h`; this shift/mask file alone cannot resolve MMIO/config offsets.
- Runtime access paths, locking rules, and read/write semantics are outside the chunk in NBIO, PCIe, and RAS driver code.
- The ASIC register generator or source database is not present in this chunk, so the authoritative reason for reserved fields, capability availability, and VF count/ordering remains external.

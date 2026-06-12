# Chunk Research: chunk_07fc81dfe45a_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 31274-31871

## Scope

This chunk is the tail of a generated AMD NBIO 7.2.0 register offset header. It contains C preprocessor constants for NBIO/BIF PCIe configuration-space register offsets, not executable driver logic.

The range starts inside the `DEV2_EPF1_1` endpoint/function block at `PCIE_BAR_ENH_CAP_LIST`, completes the remainder of the visible `DEV2_EPF1_1` enhanced-capability offsets through `PCIE_TPH_ST_TABLE_63`, then starts the `DEV2_EPF2_1` address block and covers its full visible PCI/PCIe configuration layout through `PCIE_TPH_ST_TABLE_63`. The last meaningful source line in this range is the file-level `#endif` for the offset-header include guard.

## APIs And Data Defined

- Public API surface is 590 `#define` macros: 295 register offset macros and 295 matching `_BASE_IDX` macros.
- Every visible `_BASE_IDX` macro has value `5`, binding these offsets to the same generated register-base index used by AMD register access helpers.
- The offset macro naming contract is `regBIF_CFG_DEV2_EPF<function>_1_<REGISTER_OR_FIELD>`, with endpoint/function instances `DEV2_EPF1_1` and `DEV2_EPF2_1`.
- Numeric offsets are 64-bit-looking hexadecimal constants in the generated NBIO register namespace, for example `DEV2_EPF1_1` offsets around `0x3fff80900480`-`0x3fff809004fe` and `DEV2_EPF2_1` offsets around `0x3fff80900800`-`0x3fff809008fe`.

Major visible groups:

- `DEV2_EPF1_1` continuation: PCIe BAR enhanced capability registers for BAR1-BAR6, power-budgeting capability/data registers, Dynamic Power Allocation registers, ACS, PASID, ARI, TPH Requester capability/control, and all 64 TPH steering table entries.
- `DEV2_EPF2_1` standard PCI config header: vendor/device ID, command/status, class-code and revision fields, cache/latency/header/BIST fields, BAR1-BAR6, CardBus CIS pointer, adapter/ROM/cap pointer, and interrupt/min-grant/max-latency fields.
- `DEV2_EPF2_1` conventional and PCIe capabilities: vendor capability, power-management interface, PCIe capability/device/link capability and control/status fields, MSI, MSI-X, vendor-specific enhanced capability, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, ARI, TPH Requester capability/control, and all 64 TPH steering table entries.
- Some names intentionally share the same offset because multiple PCI config fields live in one DWORD. Examples include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, `DPA_STATUS`/`DPA_CNTL`, `ACS_CAP`/`ACS_CNTL`, and pairs of `PCIE_TPH_ST_TABLE_N` entries.

## Control Flow

There is no runtime control flow in this chunk. The header only exposes compile-time symbolic addresses.

The typical consuming flow is:

1. NBIO 7.2 driver code includes `nbio_7_2_0_offset.h`, usually with the matching `nbio_7_2_0_sh_mask.h`.
2. Register helper macros use a `reg...` offset and its `reg..._BASE_IDX` companion to form an indexed MMIO or config-space access.
3. The matching shift/mask header supplies field positions for packing and extracting values at those offsets.
4. Runtime code performs reads, writes, or read-modify-write operations against NBIO PCIe configuration registers.

This chunk affects runtime behavior only indirectly. Incorrect constants here would redirect consumers to the wrong PCIe config register or the wrong endpoint/function address window while still compiling cleanly.

## State And Data Effects

- The chunk has no mutable state and performs no I/O by itself.
- Consumer reads using these offsets observe PCI identity/configuration, capability state, error-reporting state, interrupt/MSI/MSI-X state, power-management state, DPA allocation state, ACS/PASID/ARI state, and TPH steering-table state for NBIO `DEV2_EPF1_1` and `DEV2_EPF2_1`.
- Consumer writes using these offsets may affect PCI command/status bits, BAR and enhanced BAR control, MSI/MSI-X programming, AER masks/severity/status clearing, power budgeting, DPA control/allocation, ACS/PASID/ARI enablement, and TPH Requester/steering-table programming.
- The repeated offset aliases are part of the PCI configuration-space packing model. Consumers must combine these offsets with the matching bit masks from `nbio_7_2_0_sh_mask.h`; using the offset alone is not enough to distinguish packed fields.

## Dependencies

- Direct include users found in this tree include:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` also includes `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`, which defines the field shifts and masks corresponding to these offsets.
- The generated offset macros depend on AMD register-access conventions that pair `reg...` offset names with `reg..._BASE_IDX` names.
- Adjacent generated NBIO revisions, such as `nbio_7_7_0_offset.h`, contain similar blocks, but these constants are the NBIO 7.2.0-specific contract.

## Risks And Invariants

- Generated-map fidelity is the main invariant. A wrong offset or base index can silently target the wrong NBIO register, endpoint function, or packed PCI config DWORD.
- Macro spelling is part of the API. Token-pasting register helpers and register tables require the exact `regBIF_CFG_DEV2_EPF...` prefix and `_BASE_IDX` suffix.
- Shared offsets are expected for packed PCI fields and are not duplicate-definition bugs. Reviewers must distinguish intentional aliases from accidental copy/paste errors.
- TPH steering table entries are packed two entries per offset in this chunk: even/odd table symbols share one DWORD and require lower/upper-entry masks from the shift/mask header.
- `DEV2_EPF1_1` and `DEV2_EPF2_1` are structurally similar but map to different offset ranges. Copying an EPF1 macro into EPF2 code, or the reverse, can address the wrong PCIe function while preserving plausible register names.
- Registers with names containing `STATUS`, `MASK`, `SEVERITY`, `CNTL`, `PENDING`, `ALLOC`, or MSI/MSI-X fields are side-effect sensitive in typical PCIe hardware. This header does not define access width, reset value, write-one-to-clear behavior, or sequencing constraints.
- The source range includes the final `#endif`; any merged report should preserve that the requested chunk reaches the end of the generated offset header.

## Unresolved Cross-Chunk References

- Lines before 31274 contain the beginning and middle of the `DEV2_EPF1_1` block, including standard PCI config, MSI/MSI-X, vendor-specific, and AER offsets that precede the BAR enhanced capability registers visible here.
- The matching field-level semantics for every visible register live in `nbio_7_2_0_sh_mask.h`, outside this offset-header chunk.
- Runtime policy and sequencing for programming BARs, MSI/MSI-X, AER, DPA, ACS, PASID, ARI, and TPH are in consuming driver code and hardware documentation, not in this generated header.
- The address-block comment at lines 31488-31489 identifies `nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp` with base address `0xfffe12502000`; the corresponding `DEV2_EPF1_1` address-block declaration is before this chunk.
- No lines after this chunk contain additional register macros for this file; line 31871 closes the include guard.

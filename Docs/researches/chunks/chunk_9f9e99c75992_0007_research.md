# Chunk Research: chunk_9f9e99c75992_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 14631-17038

## Scope

This chunk is a data-only slice of the generated NBIO 7.2.0 register-offset header. It contains C preprocessor `#define` constants for PCIe BIFPLR configuration decode windows, all using base index `5`.

The requested range starts inside the `nbio_pcie0_bifplr1_cfgdecp` address block at `regBIFPLR1_0_PCIE_LANE_10_EQUALIZATION_CNTL_BASE_IDX`, then covers full `nbio_pcie0_bifplr2_cfgdecp`, `nbio_pcie0_bifplr3_cfgdecp`, and `nbio_pcie0_bifplr4_cfgdecp` blocks, and ends partway through `nbio_pcie0_bifplr5_cfgdecp` after `regBIFPLR5_0_LANE_11_MARGINING_LANE_STATUS`.

The range has 2,408 source lines, of which 2,392 are `#define` lines: 1,196 register-offset macros and 1,196 matching `*_BASE_IDX` macros. There are no functions, structs, enums, inline helpers, executable statements, or include-guard changes in this slice.

## APIs And Data Defined

The exported API surface is a set of macro constants named like `regBIFPLR<N>_0_<REGISTER>` and `regBIFPLR<N>_0_<REGISTER>_BASE_IDX`.

- `regBIFPLR1_0_*`: visible tail only, 158 offset macros from `0x4004a4` through `0x400532`, plus matching base-index macros. This continues a block that began before line 14631.
- `regBIFPLR2_0_*`: complete visible block, 272 offset macros from `0x400800` through `0x400932`, plus matching base-index macros. The address-block comment immediately before it names `nbio_pcie0_bifplr2_cfgdecp` with base address `0x11102000`.
- `regBIFPLR3_0_*`: complete visible block, 272 offset macros from `0x400c00` through `0x400d32`, plus matching base-index macros. It mirrors the BIFPLR2 register layout at the next stride.
- `regBIFPLR4_0_*`: complete visible block, 272 offset macros from `0x401000` through `0x401132`, plus matching base-index macros. It mirrors the BIFPLR2/BIFPLR3 layout at the next stride.
- `regBIFPLR5_0_*`: partial visible block, 222 offset macros from `0x401400` through `0x40151d`, plus 221 complete base-index macros and one offset whose base-index macro falls just after the requested range.

Major register families visible in the full BIFPLR2-4 blocks include:

- PCI configuration header and bridge window fields: vendor/device IDs, command/status, class/revision bytes, cache/latency/header/BIST, bus numbers, I/O and memory base/limit windows, ROM base, interrupt fields, bridge control, and vendor/adapter identifiers.
- Power management and PCIe capability structures: PMI, PCIe cap, device/link/slot/root capability/control/status registers, second-generation device/link/slot capability/control/status registers, MSI, SSID, and MSI-map capability registers.
- PCIe enhanced capabilities: vendor-specific, virtual channel, device serial number, advanced error reporting, secondary PCIe, access control services, multicast, L1 PM substates, downstream port containment, root-port PIO logging, ESM, data link feature, 16 GT/s PHY/link capability, margining, and CCIX/ESM transition capability registers.
- Lane-indexed controls: normal PCIe lane equalization for lanes 0-15, 16 GT/s equalization for lanes 0-15, lane margining control/status for lanes 0-15, and ESM 20 GT/s and 25 GT/s equalization controls for lanes 0-15.

Several macro names intentionally share the same numeric offset because they identify fields packed into the same PCI configuration dword or half-dword. Examples include `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, `DEVICE_CNTL` and `DEVICE_STATUS`, `LINK_CNTL` and `LINK_STATUS`, `PMI_CAP_LIST` and `PMI_CAP`, `PCIE_CAP_LIST` and `PCIE_CAP`, and paired lane control/status macros in the margining block.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time register metadata consumed by AMDGPU and display code that performs MMIO or PCIe configuration-space accesses.

The typical consuming flow is:

1. A C source includes `nbio/nbio_7_2_0_offset.h`, often together with `nbio/nbio_7_2_0_sh_mask.h`.
2. Register-table macros or direct register-access expressions paste or name a `regBIFPLR*` offset macro and its corresponding `*_BASE_IDX` macro.
3. The register access layer combines the offset with the NBIO base segment selected by base index `5`.
4. Driver code reads, writes, masks, or logs the resulting hardware register.

This chunk therefore affects control flow indirectly. Incorrect offsets can cause later initialization, PCIe link handling, error reporting, power management, or display resource setup to read or write the wrong NBIO register, which may change hardware behavior even though this header itself has no branches.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes. Its constants describe hardware state locations.

Consumer-visible state includes PCIe bridge configuration, memory and I/O decode windows, power-management state, MSI routing data, root and slot status, advanced error reporting logs and masks, ACS/MC/DPC configuration, L1 PM substate configuration, root-port PIO logs, ESM and data-link status, 16 GT/s link state, lane equalization settings, margining control/status, and CCIX/ESM transition registers.

All visible `*_BASE_IDX` values are `5`, so the base-index invariant is simple in this slice: these offsets belong to the same NBIO register segment. The instance number is carried by the macro prefix and offset range rather than by a differing base index.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes `nbio/nbio_7_2_0_offset.h` for NBIO 7.2 register access.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` also include this offset header for display resource code on ASICs using this NBIO register map.
- The matching field mask/shift header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`; this chunk only supplies register offsets and base indexes, not bitfield semantics.
- Address calculation depends on AMDGPU/NBIO register access macros and generated base-address tables outside this chunk. The literal address-block comments provide base-address context, but the macros themselves expose offsets and base index `5`.
- Neighbor generated headers such as `nbio_7_7_0_offset.h` contain similar BIFPLR register layouts; they are useful for comparison but are separate ASIC contracts.

## Risks And Invariants

- Register-map fidelity is the primary invariant. A single numeric change can silently redirect PCIe/NBIO register access.
- Each offset macro is expected to have a corresponding `*_BASE_IDX` macro with the same prefix. The only visible exception is caused by the requested line boundary: `regBIFPLR5_0_LANE_11_MARGINING_LANE_STATUS` appears at line 17038 and its base-index macro is on the next line outside this chunk.
- Shared offsets are expected for packed PCI configuration fields and capability structures. Duplicate numeric values must not be treated as errors without consulting the matching field masks.
- BIFPLR2, BIFPLR3, and BIFPLR4 are complete repeated instance blocks with a regular `0x400` stride in the visible offset ranges. Copy/paste or regeneration errors in one instance could compile cleanly while targeting another PCIe port's configuration window.
- BIFPLR1 and BIFPLR5 are partial at the requested boundaries. Any chunk-local completeness check must account for continuation before line 14631 and after line 17038.
- Token-pasting consumers depend on exact macro spelling, including the `reg` prefix, `BIFPLR<N>_0` instance component, register suffix, and `_BASE_IDX` suffix.
- Because all visible base indexes are `5`, an accidental base-index change would be high risk and hard to detect by name alone.

## Unresolved Cross-Chunk References

- Lines before 14631 contain the beginning of the `BIFPLR1_0` block, including the address-block comment and earlier configuration/capability registers.
- Line 17039 contains `regBIFPLR5_0_LANE_11_MARGINING_LANE_STATUS_BASE_IDX`; subsequent lines continue BIFPLR5 lane 12-15 margining, CCIX, ESM 20 GT/s and 25 GT/s equalization, and transition control macros.
- Field-level meanings for the registers named here require the matching `nbio_7_2_0_sh_mask.h` definitions and any PCIe/NBIO programming sequence in consuming driver code.
- Absolute MMIO or configuration-space addresses cannot be fully resolved from this chunk alone because the generated base-address tables and register-access macros are outside the requested range.
- The file contains other repeated `nbio_pcie0_bifplr*` address-block groups elsewhere; this report does not determine whether those are duplicate views, different generated address spaces, or additional replicated register maps beyond this chunk.

# Chunk Research: chunk_cd4eeed35659_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 89803-92217

## Scope

This chunk is a generated AMD NBIO 7.7.0 register field mask/shift header slice. It contains only C preprocessor constants and register-heading comments; there are no functions, structs, enums, executable statements, or include-guard boundaries in this range.

The range starts at the final field definitions for `BIFPLR1_1_PCIE_MC_OVERLAY_BAR1`, then covers late `BIFPLR1_1` PCIe capability/extended-capability fields through 32 GT link capability/status. At line 91181 it switches into `addressBlock: nbio_pcie1_bifplr2_cfgdecp`, covering the beginning and midsection of the `BIFPLR2_1` PCIe bridge/config space through `BIFPLR2_1_PCIE_LANE_3_EQUALIZATION_CNTL`.

The chunk contains 2,166 visible `#define` directives: 1,083 `__SHIFT` macros and 1,083 matching `_MASK` macros. The field sets are split across two register-prefix families: `BIFPLR1_1` and `BIFPLR2_1`.

## APIs And Data Defined

- The public API surface is a dense set of bitfield constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `__SHIFT` constants give the bit position for a field inside a register value. `_MASK` constants give the field mask used to isolate or update that value.
- These names are designed for AMD register helper macros such as `REG_GET_FIELD` and `REG_SET_FIELD`, where the register token and field token are pasted into `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- No register offsets are defined here. The matching offset constants live in `nbio_7_7_0_offset.h` as `regBIFPLR1_1_*` and `regBIFPLR2_1_*`, mostly using `BASE_IDX 5` for this address space.
- The first two lines in scope are the `MC_OVERLAY_BAR_1` shift/mask pair for `BIFPLR1_1_PCIE_MC_OVERLAY_BAR1`; the comment heading for that register is before this chunk.

Major visible `BIFPLR1_1` register families include:

- L1 PM substate capability/control fields: `PCI_PM_L1_2_SUPPORTED`, `ASPM_L1_2_SUPPORTED`, link activation, common-mode restore time, LTR threshold value/scale, and power-on timing.
- Downstream Port Containment and Root Port PIO logging: DPC capability/control/status, error source ID, PIO status/mask/severity/system-error/exception fields, header logs, and TLP prefix logs.
- ESM and CCIX capabilities: ESM capability headers/status/control plus large ESM capability registers with per-lane speed-vector fields, CCIX headers/capability/control, ESM status, and per-lane 20 GT/25 GT equalization controls.
- Data Link Feature and high-speed PHY capability fields: DLF cap/status, 16 GT link cap/control/status, parity mismatch status, 16 GT lane equalization, PCIe margining port/lane control/status, and 32 GT link cap/control/status.

Major visible `BIFPLR2_1` register families include:

- Standard PCI/PCIe bridge configuration fields: vendor/device ID, command/status, class/revision/header/BIST, bus numbers, IO/memory/prefetchable windows, ROM base, interrupt line/pin, bridge control, vendor/adapter IDs, and power-management capability/status/control.
- PCIe capability fields: device/link/slot/root capability, control, and status registers; PCIe Gen2+ device/link capability/control/status; MSI and subsystem ID capability fields; MSI mapping and vendor-specific enhanced capability fields.
- Virtual Channel resources: VC capability/control/status plus VC0 and VC1 resource capability/control/status bitfields.
- Advanced Error Reporting: enhanced capability header, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, root error command/status, error source IDs, and TLP prefix logs.
- Secondary PCIe enhanced capability and equalization: Link Control 3, lane error status, and lane 0-3 equalization control fields.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is compile-time macro expansion in code that includes this header.

The typical consuming path is:

1. `amdgpu/nbio_v7_7.c` includes `nbio_7_7_0_offset.h` and `nbio_7_7_0_sh_mask.h`.
2. NBIO code reads or writes a register using a `regBIF...` offset from the offset header through helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `RREG32_PCIE_PORT`, or `WREG32_PCIE_PORT`.
3. Field update/extract helpers paste the register and field tokens into the matching `__SHIFT` and `_MASK` macros defined by this header.
4. The resulting bit operations configure or query hardware registers.

This chunk therefore affects runtime behavior indirectly. Wrong masks or shifts can cause a consumer to test, clear, set, or preserve the wrong bits while all C code still compiles.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used to manipulate MMIO register values in AMD NBIO/PCIe configuration space.
- Hardware state affected by downstream consumers includes PCIe L1 substate enablement/timing, DPC and Root Port PIO error signaling, AER reporting/masking/severity, link capability/control/status reporting, MSI/MSI mapping fields, bridge window configuration, slot/root status, VC resource setup, lane equalization, lane margining, CCIX/ESM capability state, and TLP/header error logs.
- Several registers expose status or log fields. Consumers must preserve write-one-to-clear or hardware-owned semantics defined outside this header; the macros only identify bits.
- Some masks span full 32-bit values, for example overlay BARs and TLP/header log words. Others are narrow packed fields with adjacent neighbors, making shift/mask fidelity important for read-modify-write operations.

## Dependencies

- Direct include user found in this tree: `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`.
- Companion offset header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`, which defines the `regBIFPLR1_1_*` and `regBIFPLR2_1_*` register addresses corresponding to these field masks.
- Companion/default-value data: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`, which contains defaults for many visible registers such as `smnBIFPLR1_1_PCIE_L1_PM_SUB_*_DEFAULT` and `smnBIFPLR2_1_PCIE_*_DEFAULT`.
- Consuming helpers are part of the AMDGPU register-access infrastructure, including `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- Nearby generated NBIO headers for other IP revisions, such as `nbio_7_0_sh_mask.h` and `nbio_7_2_0_sh_mask.h`, contain structurally similar field definitions but are not interchangeable contracts for NBIO 7.7.0.

## Risks And Invariants

- Numeric fidelity is the main invariant. Changing one shift or mask can silently corrupt register programming, especially in packed PCIe capability and AER fields.
- Register/field token spelling is part of the API. Token-pasting helpers require exact names like `BIFPLR2_1_PCIE_UNCORR_ERR_MASK__CPL_TIMEOUT_ERR_MASK_MASK`; renaming or normalizing doubled `MASK` suffixes would break consumers.
- Mask/shift pairs must stay consistent. Every visible field in this chunk has both a `__SHIFT` and `_MASK` macro; generated validation should preserve that pairing.
- The chunk starts mid-register: `BIFPLR1_1_PCIE_MC_OVERLAY_BAR1` has its heading and possibly preceding context outside the range. Treating this slice as standalone loses that context.
- The chunk ends mid-family: only `BIFPLR2_1_PCIE_LANE_0_EQUALIZATION_CNTL` through lane 3 are visible. Later lane equalization registers continue after line 92217.
- Shared register offsets are expected in the companion offset header. For example capability/control pairs and per-lane groups can alias the same 32-bit register while exposing different field names; duplicate offset values are not automatically errors.
- PCIe status, error, and log registers often have side-effectful hardware semantics. A mask being defined here does not imply it is safe to write the field without the device-specific access sequence.
- Because the file is generated, manual edits are high risk unless tied to a documented hardware-register database correction and checked against the matching offset/default headers.

## Unresolved Cross-Chunk References

- The heading and preceding register context for `BIFPLR1_1_PCIE_MC_OVERLAY_BAR1` are before line 89803.
- `BIFPLR1_1` earlier PCIe capability, ACS, MC, and lane-equalization definitions before this chunk are needed to understand the full capability-chain layout.
- `BIFPLR2_1_PCIE_LANE_4_EQUALIZATION_CNTL` through later `BIFPLR2_1` PCIe capability groups continue after line 92217.
- Absolute register addresses and base-index selection require `nbio_7_7_0_offset.h`; this chunk only provides field layout.
- Runtime safety rules for status clearing, error logging, DPC/AER behavior, PM substates, and equalization sequencing are implemented or documented outside this header.
- The generator or source register database that explains capability ordering, reserved bits, aliases, and revision differences is not visible in this chunk.

# Chunk Research: chunk_dd52aeebba3a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/pcie/pcie_6_1_0_sh_mask.h`  
Line range: 1-2356

## Scope And Purpose

This chunk is the opening half of an AMD GPU PCIe 6.1.0 generated register field header. It starts with the AMD MIT-style license and include guard `_pcie_6_1_0_SH_MASK_HEADER`, then exposes preprocessor constants for register bitfields. The file has no C functions, structs, enums, storage, or executable code; its API surface is entirely `#define` names consumed by other AMDGPU code at compile time.

The visible contract follows the AMD ASIC register convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit position for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask already positioned within the register word.
- Register groups are introduced by comments such as `//PCIE_LC_CNTL`; address-space groupings are introduced by `// addressBlock: ...`.
- The matching register offsets and base indices are expected to come from the sibling header `pcie_6_1_0_offset.h`, which defines `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX`.

Within lines 1-2356, there are 2184 `#define` lines: 1096 shift macros, 1087 mask macros, and the include guard define. The apparent shift/mask imbalance is because this chunk ends in the middle of the `PCIE_CNTL` register definition.

## Visible API Surface

The chunk defines field masks for four visible address blocks:

- `pcie_container_pcs0_pcie_lcu_pcie_pcs_prime_pcie_master_x1_xx16_pcs_prime_dir`: DXIO hardware identity/linkage and MAC capabilities.
- `pcie_container_pcie0_pswuscfg0_cfgdecp`: PCI config-space command/status, per-lane equalization controls for lanes 0-15, LTR capability, L1 PM substate capability/control, and margining capability list fields.
- `pcie_container_pcie0_pswusp0_pciedir_p`: the largest visible block, covering port control, requester ID, error control, RX/TX datapath controls, credit accounting, error injection, link-control state machines, strap controls, link power substates, equalization settings for 8GT/16GT/32GT, save/restore controls, and flow-control counters.
- `pcie_container_pcie0_pciedir`: begins near the end of the chunk with non-port-prefixed `PCIE_RESERVED`, `PCIE_SCRATCH`, RX NAK counters, and the start of `PCIE_CNTL`.

Notable macro families visible in this range:

- PCI configuration fields: `COMMAND__*`, `STATUS__*`, `LATENCY__*`, `HEADER__*`.
- Per-lane equalization: `PCIE_LANE_0_EQUALIZATION_CNTL__*` through `PCIE_LANE_15_EQUALIZATION_CNTL__*`.
- PCIe low-power/LTR capability fields: `PCIE_LTR_*`, `PCIE_L1_PM_SUB_*`, and `PCIE_LC_L1_PM_SUBSTATE*`.
- Error and debug controls: `PCIE_ERR_CNTL__*`, `PCIEP_ERROR_INJECT_PHYSICAL__*`, `PCIEP_ERROR_INJECT_TRANSACTION__*`, ECC fields, and link-management status/mask macros.
- Link training and speed controls: `PCIE_LC_CNTL*`, `PCIE_LC_TRAINING_CNTL__*`, `PCIE_LC_LINK_WIDTH_CNTL__*`, `PCIE_LC_SPEED_CNTL*`, `PCIE_LC_EQ_CNTL_8GT__*`, `PCIE_LC_EQ_CNTL_16GT__*`, and `PCIE_LC_EQ_CNTL_32GT__*`.
- TX/RX sequencing and credit accounting: `PCIE_RX_CREDITS_ALLOCATED_*`, `PCIE_TX_SEQ__*`, `PCIE_TX_REPLAY__*`, `PCIE_TX_CREDITS_*`, and `PCIE_FC_*`.

Several register comments have no field macros in this chunk, notably `DXIO_LINKAGE_KPMX`, `DXIO_LINKAGE_KPFIFO`, and `DXIO_LINKAGE_KPNP`. The sibling offset header still defines register addresses for these names, so their lack of masks likely means no named bitfields were generated for this mask header section.

## Control Flow

There is no runtime control flow. The practical control flow is compile-time inclusion:

1. A driver source or ASIC-specific header includes the PCIe 6.1.0 offset header and this shift/mask header.
2. Register accessor code reads or writes `reg<REGISTER>` addresses, selecting the correct base through `reg<REGISTER>_BASE_IDX`.
3. Call sites compose field values by clearing a `<FIELD>_MASK`, shifting an unmasked value by `<FIELD>__SHIFT`, and OR-ing it into the register value.
4. Read paths extract fields by applying `<FIELD>_MASK` and shifting down by `<FIELD>__SHIFT`.

The macros themselves do not enforce access ordering, locking, posted-write flushes, power-state constraints, or register side effects. Those constraints live in the call sites and in the hardware register specification.

## State Model

This header owns no mutable software state. It describes hardware register state layout:

- Single-bit feature enables/disables and status bits, for example command enables, link reset bits, ASPM/L1 controls, error-reporting masks, and replay controls.
- Multi-bit values embedded in 16-bit or 32-bit registers, for example lane widths, link speeds, equalization coefficients, credit counts, timeout values, and thresholds.
- Full-register masks such as `0xFFFFFFFFL` for scratch, reserved, counter, or address-low/address-high style registers.

The generated values are hardware ABI. Changing them changes how driver code interprets or programs PCIe hardware, even though the header contains no executable logic.

## Dependencies And Integration Points

The direct dependency is the C preprocessor. The indirect dependencies are the AMDGPU register access layers and the sibling address header:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/pcie/pcie_6_1_0_offset.h` provides the register offsets and base indices that pair with these field constants.
- AMDGPU code in other ASIC generations demonstrates the expected usage pattern, for example clearing `PCIE_LC_CNTL__LC_L0S_INACTIVITY_MASK`, then setting a value shifted by `PCIE_LC_CNTL__LC_L0S_INACTIVITY__SHIFT`.
- The namespace is global after inclusion; there is no C namespace isolation. The include guard prevents duplicate definition from repeated inclusion, but not from conflicting macro names in other headers included into the same translation unit.

The line-range chunk does not show the closing include guard or later register families, so full-file integration depends on subsequent chunks.

## Risks And Edge Cases

- Hardware ABI risk: every mask and shift value is a contract with PCIe 6.1.0 hardware. A wrong bit position can silently corrupt unrelated register fields.
- Naming collision risk: generic macro names such as `COMMAND__MEM_ACCESS_EN_MASK` and `STATUS__CAP_LIST_MASK` can conflict if multiple ASIC register headers with overlapping names are included together without higher-level include discipline.
- Partial-register risk at the chunk boundary: lines 2347-2356 begin `PCIE_CNTL` and define only its first nine shift macros. The remaining shift macros and all masks for that register are outside this chunk, starting after line 2356.
- Width/sign risk: masks use integer literals with an `L` suffix. Fields using high bits such as `0x80000000L` rely on compiler/platform treatment of `long`; Linux builds normally tolerate this, but careless casts or signed arithmetic at call sites can still be fragile.
- Reserved/side-effect risk: macros expose fields named `RESERVED`, `HWINIT_WR_LOCK`, reset, error injection, and debug controls. The header does not indicate whether fields are read-only, write-one-to-clear, lock-protected, destructive, or safe only during specific power/link states.
- Generated-header drift: this file should remain synchronized with the matching offset header and hardware spec. Manual edits would be difficult to validate by inspection because the visible chunk contains more than a thousand field definitions.

## Unresolved Cross-Chunk References

- The `PCIE_CNTL` register definition is incomplete in this chunk. Subsequent lines contain the rest of its shifts and masks, including masks for fields already started here.
- The file-level closing `#endif` is outside this chunk, so include-guard completion must be verified in a later chunk.
- Later chunks are needed to cover the remainder of `pcie_container_pcie0_pciedir` and any additional address blocks/register families after `PCIE_CNTL`.
- Any final per-file report should merge this chunk with later chunks to describe the complete PCIe 6.1.0 register namespace and to verify that every visible shift has a matching mask across the whole file.

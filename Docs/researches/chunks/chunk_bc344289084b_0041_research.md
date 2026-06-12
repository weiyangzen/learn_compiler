# Chunk Research: chunk_bc344289084b_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 97376-99695

## Scope

This chunk is part of AMDGPU's generated NBIO 7.2.0 ASIC register shift/mask header. It contains C preprocessor constants only: each register field is exported as a `#define` ending in `__SHIFT` or `_MASK`. There are no functions, structs, enums, runtime branches, or storage definitions in this range.

The chunk begins mid-register in the `BIFP5_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES` family and then covers the remainder of a large `BIFP5` PCIe link-control region. It switches at line 98507 to `// addressBlock: nbio_pcie0_bifp6_pciedir_p` and starts the parallel `BIFP6` PCIe directory block, ending mid-register in `BIFP6_PCIEP_STRAP_LC2`.

## API Surface

The API is the macro namespace consumed by AMDGPU register access helpers. For a field named `REG__FIELD`, the generated pair normally supplies:

- `REG__FIELD__SHIFT`: bit position for packing/unpacking field values.
- `REG__FIELD_MASK`: bit mask for isolating the field in a 32-bit register value.

The BIFP5 portion exposes PCIe link-management and link-training fields, including:

- `BIFP5_PCIE_LC_CNTL`, `LC_TRAINING_CNTL`, `LC_LINK_WIDTH_CNTL`, `LC_N_FTS_CNTL`, `LC_SPEED_CNTL`, and `LC_STATE0` through `LC_STATE5`.
- Link-management status/mask/control registers: `BIFP5_PCIE_LINK_MANAGEMENT_STATUS`, `BIFP5_PCIE_LINK_MANAGEMENT_MASK`, `BIFP5_PCIE_LINK_MANAGEMENT_CNTL`, and `BIFP5_PCIE_LINK_MANAGEMENT_CNTL2`.
- Link-control extension registers `BIFP5_PCIE_LC_CNTL2` through `LC_CNTL12`, covering ASPM/L1/L23 behavior, reconfiguration, hot reset, lane powerdown, equalization, retimer presence, ESM, LSLD, refclk, rx-standby, and recovery controls.
- Equalization/preset families such as `BIFP5_PCIE_LC_FORCE_COEFF`, `LC_FORCE_COEFF2`, `LC_FORCE_EQ_REQ_COEFF`, `LC_FORCE_EQ_REQ_COEFF2`, and `LC_BEST_EQ_SETTINGS`.
- Strap and PM substate families: `BIFP5_PCIEP_STRAP_LC`, `STRAP_MISC`, `STRAP_LC2`, `BIFP5_PCIE_LC_L1_PM_SUBSTATE`, `LC_L1_PM_SUBSTATE2`, and `LC_PORT_ORDER`.
- Sideband/support registers such as `BIFP5_PCIEP_HPGI`, `HPGI_PRIVATE`, `HCNT_DESCRIPTOR`, `BCH_ECC_CNTL`, `PERF_CNTL_COUNT_TXCLK`, `PERF_CNTL_COUNT_TXCLK_LC`, and `LC_SAVE_RESTORE_1/2/3`.

The BIFP6 portion starts a new address block and exports the same style of constants for the sixth PCIe port/directory. It includes port, TX/RX, flow-control, error, error-injection, LTR, AER, and link-control families:

- Basic port/TX fields: `BIFP6_PCIEP_RESERVED`, `PCIEP_SCRATCH`, `PCIEP_PORT_CNTL`, `BIFP6_PCIE_TX_CNTL`, `TX_REQUESTER_ID`, `TX_VENDOR_SPECIFIC`, `TX_REQUEST_NUM_CNTL`, `TX_SEQ`, `TX_REPLAY`, `TX_ACK_LATENCY_LIMIT`, `TX_NOP_DLLP`, and `TX_SKID_CTRL`.
- TX credit and CCIX fields: `TX_CREDITS_ADVT_*`, `TX_CREDITS_INIT_*`, `TX_CREDITS_STATUS`, `TX_CREDITS_FCU_THRESHOLD`, `TX_CCIX_PORT_CNTL0/1`, `CCIX_STACKED_BASE`, `CCIX_STACKED_LIMIT`, and `CCIX_MISC_STATUS`.
- Flow-control and RX fields: `PCIE_FC_*`, `PCIE_FC_*_VC1`, `PCIE_RX_CNTL`, `RX_CNTL3`, `RX_EXPECTED_SEQNUM`, `RX_VENDOR_SPECIFIC`, and `RX_CREDITS_ALLOCATED_*`.
- Error and diagnostics fields: `BIFP6_PCIE_ERR_CNTL`, `PCIEP_ERROR_INJECT_PHYSICAL`, `PCIEP_ERROR_INJECT_TRANSACTION`, `PCIEP_NAK_COUNTER`, LTR threshold fields, AER private mask/trigger fields, and the beginning of BIFP6 link-control/strap families.

## Control Flow

There is no executable control flow. Build-time control is limited to normal preprocessor symbol availability from including this header. Runtime behavior is created in callers that combine these constants with register read/modify/write helpers.

The apparent order is significant for human and generated-file navigation: BIFP5 link-control fields are grouped by register comment, then line 98507 starts the BIFP6 address block. The BIFP6 section first defines lower-level PCIe protocol/TX/RX/error fields before entering link-control fields that mirror BIFP5.

## State

This chunk defines no mutable software state. The constants describe hardware register state:

- Link state history appears through `LC_STATE0` through `LC_STATE5`, which expose current and previous link-controller state fields.
- Link speed, width, power, bandwidth, equalization, ESM, L1 substate, LSLD, and refclk fields describe live PCIe controller state or control knobs.
- TX/RX credit, replay, sequence, NAK counter, and flow-control fields represent PCIe protocol accounting.
- Error-control and error-injection macros expose hardware error generation, masking, logging, and status controls.
- Strap fields represent configuration inputs or latched capability controls rather than ordinary software-owned state.

## Dependencies

The chunk depends on the rest of `nbio_7_2_0_sh_mask.h` for header guards, neighboring register families, and complete BIFP5/BIFP6 coverage. The macros are expected to be paired with address/register-name definitions from related generated NBIO headers, commonly `*_d.h` or `*_offset.h` files in the same ASIC register tree. Callers also depend on AMDGPU's register access and bitfield helper conventions to combine `__SHIFT` and `_MASK` safely.

The BIFP5 and BIFP6 macro naming mirrors nearby BIF port blocks. Any generated consumer or script must preserve the full prefix, because otherwise same-named fields such as `LC_SPEED_CNTL__LC_CURRENT_DATA_RATE` would collide between ports.

## Risks

- Field names and masks are hardware-contract data. A one-bit error in either a `__SHIFT` or `_MASK` can silently program the wrong hardware field.
- Several control fields can affect link training, speed negotiation, ASPM/L1/L23 power transitions, receiver detection, equalization, hot reset, and error injection. Misuse by callers can destabilize PCIe links or hide real errors.
- Some register names contain `MASK` as part of the register name, for example `BIFP6_PCIE_LINK_MANAGEMENT_MASK__..._MASK_MASK`. Tools that split only on `_MASK` suffix can misparse these symbols.
- The chunk includes empty register comments with no field macros, such as `BIFP6_PCIE_TX_CNTL_2` and `BIFP6_PCIEP_RX_CAPTURED_LTR_CTRL_STATUS`. This may be intentional reserved/generated output, but simplistic validators could report missing definitions.
- The line range cuts through generated register families at both boundaries. A merged report must avoid treating the first and last visible families as complete.
- All constants use `L`-suffixed hexadecimal literals. Callers should use appropriately wide unsigned arithmetic when shifting or composing values, especially for high-bit masks such as `0x80000000L`.

## Unresolved Cross-Chunk References

- Lines before 97376 contain the beginning of `BIFP5_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES`; this chunk only sees the final BIFP5 non-snoop LTR threshold shifts and all associated masks.
- Lines after 99695 contain the remaining masks for `BIFP6_PCIEP_STRAP_LC2` and likely continue the BIFP6 link-control/strap set.
- Address offsets, register indices, header guards, and helper macros are outside this chunk and must be resolved from adjacent generated headers or other chunks of this same file.
- Call-site semantics, including which fields are written during bring-up, power management, reset, debug, or error injection flows, are outside this header chunk and require driver-source references.

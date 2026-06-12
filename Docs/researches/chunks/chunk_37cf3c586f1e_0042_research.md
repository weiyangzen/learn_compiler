# Chunk Research: chunk_37cf3c586f1e_0042

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 99696-102096

## Scope

This chunk is a generated-style bitfield mask section for AMD NBIO 7.2.0 register definitions. It contains C preprocessor macros that describe register field shifts and masks for BIFP6/PCIE/NBIO reset, power, performance, strap, PRBS, clock, CAM, and DMA dropped-log registers.

The visible range starts in the middle of `BIFP6_PCIEP_STRAP_LC2` and ends in the middle of `NP_DMA_DROPPED_LOG_LOWER`. Within the chunk, complete or mostly complete register groups include:

- BIFP6 PCIe link-control and strap fields: `BIFP6_PCIE_LC_L1_PM_SUBSTATE`, `BIFP6_PCIE_LC_CNTL8` through `CNTL12`, `BIFP6_PCIE_LC_FORCE_COEFF2`, `BIFP6_PCIE_LC_FORCE_EQ_REQ_COEFF2`, save/restore controls, HPGI, BCH ECC, port order, and TXCLK perf controls.
- `nbio_pcie0_pciedir` PCIE fields: general control/configuration, TX/RX tracking, master/slave behavior, AER mask, LC state/status history, TX/RX last-TLP capture, I2C expansion/data, link power management, P-layer status/control, CCIX TX/RX controls, SDP controls, CLKREQ mapping, attribute overrides, and performance counters.
- PCIe capability strap and test fields: `PCIE_STRAP_F0`, `PCIE_STRAP_NTB`, `PCIE_STRAP_MISC`, `PCIE_STRAP_MISC2`, `PCIE_STRAP_PI`, `PCIE_STRAP_I2C_BD`, and PRBS control/status/error counters.
- Software reset fields: `SWRST_COMMAND_STATUS`, `SWRST_GENERAL_CONTROL`, `SWRST_COMMAND_0/1`, `SWRST_CONTROL_0` through `SWRST_CONTROL_6`, and endpoint reset command/control.
- Clock/power and link-count fields: `CPM_CONTROL`, `CPM_SPLIT_CONTROL`, `CPM_CONTROL_EXT`, `SMN_APERTURE_ID_A/B`, `LNCNT_*`, `PCIE_PGMST_CNTL`, `PCIE_PGSLV_CNTL`, `LC_CPM_CONTROL_0/1`, RX margin controls, and presence-detect selection.
- Later address blocks: fast-register aperture, miscellaneous NBIO software interrupt/status controls, CAM target/index controls, and posted/non-posted DMA dropped-log bitmaps.

The requested 2401-line range contains 2178 `#define` lines, including 1091 `__SHIFT` definitions and 1102 mask-related definitions. The mismatch is expected at chunk boundaries and for non-shift mask names such as `NBIO_CLKREQb_MAP_CNTL__PCIE_CLKREQB_CNTL_MASK_MASK`.

## APIs And Definitions

The API surface is entirely preprocessor constants. There are no C functions, structs, enums, inline helpers, includes, or executable statements in this chunk.

Most entries follow a generated register-field pattern:

- A comment naming a register, such as `//PCIE_CNTL`.
- One or more `REGISTER__FIELD__SHIFT` macros giving the least-significant bit of each field.
- Matching `REGISTER__FIELD_MASK` macros giving the bit mask for each field.

Important macro families exposed by this chunk:

- Link/power-management fields for L1 substates, 8GT/16GT equalization, retimer presence, coefficient forcing, ESM timing, link save/restore, CPM clock gating, L1/L1.1/L1.2 power gating, and link-count controls.
- PCIe transaction/control fields for payload/read-request size overrides, 10-bit and extended tags, posted/non-posted/completion ordering attributes, atomic operation behavior, malformed/unsupported request handling, completion timeout behavior, and SDP sideband behavior.
- Status and debug capture fields for LC previous-state history (`PCIE_LC_STATE6` through `PCIE_LC_STATE11`), link width/status, TX idle/readiness status, WPR status, last received/transmitted TLP words, PRBS lock/error counters, and DMA dropped-log bitmaps.
- Reset command/control fields for per-port reset bits, PCS reset bits 0-15, BIF0 reset domains, endpoint hot/link-down/link-disable reset triggers, reset enable/attenuation/write-enable mirrors, and training hold controls.
- Strap fields that determine advertised PCIe features for F0 and NTB, including MSI, VC, DSN, AER, ACS, BAR, power, DPA, ATS, Page Request, PASID, ECRC, atomic, SR-IOV, ARI, LTR, OBFF, TPH, generation compliance, Gen4/16GT, margining, and clock PM capability.

These macros are intended to be paired with register address macros from `nbio_7_2_0_offset.h` or adjacent generated register headers. Consumers typically use the shift/mask macros with AMDGPU register access and bitfield helper patterns to construct read-modify-write values or decode status registers.

## Control Flow

There is no runtime control flow. The only ordering is generated textual ordering by hardware block and register.

The chunk transitions through these logical blocks:

- Tail of BIFP6 PCIe strap/link-control definitions.
- `addressBlock: nbio_pcie0_pciedir`, containing the main PCIe directory register field definitions.
- Empty or placeholder address-block markers for NB config and several PCIE0/NBIF1 shadow config decode blocks.
- `addressBlock: nbio_iohub_nb_fastreg_fastreg_cfgdec`, with `FASTREG_APERTURE`.
- `addressBlock: nbio_iohub_nb_misc_misc_cfgdec`, containing NBIO software interrupt/status, CAM, and DMA dropped-log field definitions.

Within repeated bitmap registers, fields are laid out monotonically by bit number. Examples include PCS reset controls, PRBS error counters, and `P_DMA_DROPPED_LOG_*` / `NP_DMA_DROPPED_LOG_LOWER`, where field suffixes `_0` through `_31` map directly to shifts `0x0` through `0x1f` and masks `0x00000001L` through `0x80000000L`.

## State And Data Model

This chunk defines immutable compile-time constants only. It does not allocate memory, define objects, mutate state, or perform I/O.

The data model is a register-field schema:

- The register name appears before the double underscore.
- The field name appears between the double underscore and the suffix.
- `__SHIFT` gives the field offset.
- `_MASK` gives the bit mask, generally as a 32-bit hexadecimal constant with an `L` suffix.

Several groups describe stateful hardware even though this file itself has no state:

- Link and power state: L1 substates, CPM power-gating state, LC status, inactive lane counts, training hold bits, and CLKREQ mapping.
- Transaction state and policy: request/completion ordering, split behavior, tags, payload sizes, atomic operations, poison handling, and SDP disconnect behavior.
- Debug/telemetry state: performance counter controls/counts, TX/RX last TLP capture, PRBS counters, LC previous-state history, WPR status, and DMA dropped logs.
- Reset state: command, status, enable, attenuation, and write-enable fields for port, PCS, BIF0, endpoint, and training reset domains.

Address-block comments indicate that these field macros span more than one register aperture, but the address offsets and access methods are outside this chunk.

## Dependencies

Direct compile-time dependencies are minimal because the chunk only defines macros. Practical use depends on:

- Matching register offset/address definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`.
- AMDGPU/NBIO register access code that includes this header and uses the exact generated macro names.
- Bitfield helper conventions that combine `*_MASK` and `*__SHIFT` values safely during read-modify-write sequences.
- Adjacent chunks in this same header for incomplete boundary groups and for address-block context before and after the requested range.

No local symbols from this chunk depend on C types, functions, or declarations beyond the C preprocessor.

## Risks

- Boundary incompleteness: the chunk starts at `BIFP6_PCIEP_STRAP_LC2__STRAP_ESM_PHY_REACH_LEN_CAP_MASK`; the corresponding register comment, shift definitions, and first mask are immediately before line 99696.
- Boundary continuation: the chunk ends at `NP_DMA_DROPPED_LOG_LOWER__NP_DMA_DROPPED_LOG_LOWER_23_MASK`; masks 24-31 and `NP_DMA_DROPPED_LOG_UPPER` continue after line 102096.
- Generated-name fragility: consumers use exact macro names. A typo in register prefix, field spelling, `SHIFT`, or `MASK` suffix would produce compile failures or incorrect bit manipulation.
- Register semantic risk: many fields control PCIe link training, equalization, reset, power gating, request ordering, atomics, and error handling. Incorrect use in driver code can cause link instability, hidden errors, power-management regressions, or incorrect PCIe capability advertisement.
- Read/write semantic ambiguity: this header records bit positions only. It does not state whether fields are read-only, write-one-to-clear, sticky, strap-latched, hardware-owned, or safe for read-modify-write.
- Type-width assumptions: masks use an `L` suffix, including high-bit values such as `0x80000000L`. Driver code should rely on established unsigned register types/helpers rather than ad hoc signed arithmetic.

## Unresolved Cross-Chunk References

- `BIFP6_PCIEP_STRAP_LC2` begins before this chunk. Lines before 99696 contain the register comment, all visible shift macros, and `STRAP_ESM_MODE_SUPPORTED_MASK`; this chunk contains only the remaining masks for that register.
- `NP_DMA_DROPPED_LOG_LOWER` continues after this chunk. Lines after 102096 contain masks for bits 24-31 and then the `NP_DMA_DROPPED_LOG_UPPER` register.
- Address-block comments for NB config and PCIE/NBIF shadow config decode regions appear without field definitions in this chunk; their actual register content is outside the requested range or omitted from this generated section.
- Register offsets for all listed fields are unresolved here and must be taken from `nbio_7_2_0_offset.h` or another paired generated offset header.
- Hardware access semantics, reset sequencing requirements, and safe programming order are not documented in this mask header and must be resolved from driver call sites or ASIC documentation.

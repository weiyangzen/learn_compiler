# Chunk Research: chunk_051f5261a4fc_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 25145-27421

## Scope

This chunk is part of a generated AMD NBIO 7.9 register shift/mask header. It contains only preprocessor constants; there are no C functions, structs, enums, storage definitions, or runtime branches in the chunk. The API surface is the set of `#define` macros used by driver code together with companion register offset definitions.

The chunk begins in the middle of `PARITY_ERROR_STATUS_UNCORR_GRP14` and ends after only the first field of `PCIE0PortBExtCorr_ACTION_CONTROL`, so both boundaries depend on adjacent chunks for complete register-family coverage.

## APIs And Macro Families

### Uncorrected parity status continuation

Lines 25145-25324 define the tail of `PARITY_ERROR_STATUS_UNCORR_GRP14` and complete groups 15 and 16.

- `PARITY_ERROR_STATUS_UNCORR_GRP14__ParityErrDetected_Id14..Id31__SHIFT`
- `PARITY_ERROR_STATUS_UNCORR_GRP14__ParityErrDetected_Id0..Id31_MASK`
- `PARITY_ERROR_STATUS_UNCORR_GRP15__ParityErrDetected_Id0..Id31__SHIFT`
- `PARITY_ERROR_STATUS_UNCORR_GRP15__ParityErrDetected_Id0..Id31_MASK`
- `PARITY_ERROR_STATUS_UNCORR_GRP16__ParityErrDetected_Id0..Id31__SHIFT`
- `PARITY_ERROR_STATUS_UNCORR_GRP16__ParityErrDetected_Id0..Id31_MASK`

Each `ParityErrDetected_IdN` field maps one bit position to one parity-detection ID: shifts run from `0x0` through `0x1f`, and masks run from `0x00000001L` through `0x80000000L`. For group 14, this chunk does not include `Id0..Id13` shifts; those are immediately before the requested line range.

### Corrected parity status

Lines 25325-26364 define `PARITY_ERROR_STATUS_CORR_GRP*` fields for groups `0..7` and `10..17`.

- Present groups: `GRP0`, `GRP1`, `GRP2`, `GRP3`, `GRP4`, `GRP5`, `GRP6`, `GRP7`, `GRP10`, `GRP11`, `GRP12`, `GRP13`, `GRP14`, `GRP15`, `GRP16`, `GRP17`
- Each group exposes `ParityErrDetected_Id0..Id31__SHIFT` and `ParityErrDetected_Id0..Id31_MASK`
- Each group uses the same one-bit-per-ID layout: shift `N`, mask `1U << N`, expressed as hex literals with `L` suffix

Groups 8 and 9 are absent from this visible chunk. That may reflect omitted hardware groups in this ASIC register block, but the surrounding offset/default headers would need to confirm whether the groups are absent globally or simply defined elsewhere.

### Corrected parity counters

Lines 26365-26444 define `PARITY_COUNTER_CORR_GRP*` for the same corrected groups `0..7` and `10..17`.

Each counter group has:

- `ThresholdCounter__SHIFT` at `0x0`
- `ThresholdCounter_MASK` as `0x0000FFFFL`
- `ResetEn__SHIFT` at `0x1f`
- `ResetEn_MASK` as `0x80000000L`

The low 16 bits hold a threshold/counter value, while bit 31 is a reset-enable bit. Bits 16-30 are not named in this chunk.

### UCP parity status

Lines 26445-27159 define `PARITY_ERROR_STATUS_UCP_GRP*` fields for groups `0..7` and `10..12`.

- Present groups: `GRP0`, `GRP1`, `GRP2`, `GRP3`, `GRP4`, `GRP5`, `GRP6`, `GRP7`, `GRP10`, `GRP11`, `GRP12`
- Each group exposes `ParityErrDetected_Id0..Id31__SHIFT` and `ParityErrDetected_Id0..Id31_MASK`
- Layout again matches a 32-bit one-bit-per-ID status register

Groups 8 and 9 are absent here as well. UCP groups beyond 12 are not visible in this chunk.

### UCP parity counters

Lines 27160-27214 define `PARITY_COUNTER_UCP_GRP*` for UCP groups `0..7` and `10..12`.

The field layout matches corrected parity counters:

- `ThresholdCounter`: shift `0x0`, mask `0x0000FFFFL`
- `ResetEn`: shift `0x1f`, mask `0x80000000L`

### Miscellaneous RAS control

Lines 27215-27248 define small RAS control and scratch registers:

- `MISC_SEVERITY_CONTROL`
  - `ErrEventErrSev`: shift `0x4`, mask `0x00000030L`
  - `PcieParityErrSev`: shift `0x6`, mask `0x000000C0L`
- `MISC_RAS_CONTROL`
  - `PIN_NMI_SyncFlood_En`, `GNB_SB_LinkNeverDis`
  - output-disable controls for interrupt, link-disable, and sync-flood outputs
  - PCIe NMI/SCI/SMI enables
  - software SCI/SMI/NMI enables
- `RAS_SCRATCH_0` and `RAS_SCRATCH_1`
  - full-width 32-bit scratch fields: shift `0x0`, mask `0xFFFFFFFFL`

### Error action controls

Lines 27249-27421 define repeated action-control layouts for general RAS/parity events and PCIe port events:

- Generic event families: `ErrEvent_ACTION_CONTROL`, `ParitySerr_ACTION_CONTROL`, `ParityFatal_ACTION_CONTROL`, `ParityNonFatal_ACTION_CONTROL`, `ParityCorr_ACTION_CONTROL`
- PCIe0 Port A families: `PCIE0PortASerr_ACTION_CONTROL`, `PCIE0PortAIntFatal_ACTION_CONTROL`, `PCIE0PortAIntNonFatal_ACTION_CONTROL`, `PCIE0PortAIntCorr_ACTION_CONTROL`, `PCIE0PortAExtFatal_ACTION_CONTROL`, `PCIE0PortAExtNonFatal_ACTION_CONTROL`, `PCIE0PortAExtCorr_ACTION_CONTROL`, `PCIE0PortAParityErr_ACTION_CONTROL`
- PCIe0 Port B families visible before the chunk ends: `PCIE0PortBSerr_ACTION_CONTROL`, `PCIE0PortBIntFatal_ACTION_CONTROL`, `PCIE0PortBIntNonFatal_ACTION_CONTROL`, `PCIE0PortBIntCorr_ACTION_CONTROL`, `PCIE0PortBExtFatal_ACTION_CONTROL`, `PCIE0PortBExtNonFatal_ACTION_CONTROL`, and the beginning of `PCIE0PortBExtCorr_ACTION_CONTROL`

The repeated action-control layout is:

- `APML_ERR_En`: shift `0x0`, mask `0x00000001L`
- `IntrGenSel`: shift `0x1`, mask `0x00000006L`
- `LinkDis_En`: shift `0x3`, mask `0x00000008L`
- `SyncFlood_En`: shift `0x4`, mask `0x00000010L`

For `PCIE0PortBExtCorr_ACTION_CONTROL`, only `APML_ERR_En__SHIFT` is in the requested range. The remaining fields are in the following chunk.

## Control Flow

There is no executable control flow in this chunk. These macros feed compile-time expressions used by NBIO and RAS code to build register values, extract bitfields from register reads, or mask status bits. The effective runtime flow is external: driver code includes this header, selects a register offset from `nbio_7_9_0_offset.h`, then applies these shift/mask constants in read-modify-write or status-decoding logic.

## State Model

The represented hardware state is NBIO RAS/parity state:

- `PARITY_ERROR_STATUS_UNCORR_*`, `PARITY_ERROR_STATUS_CORR_*`, and `PARITY_ERROR_STATUS_UCP_*` expose 32 one-bit status slots per group, named `ParityErrDetected_Id0..Id31`.
- `PARITY_COUNTER_CORR_*` and `PARITY_COUNTER_UCP_*` expose low 16-bit threshold/counter state plus a bit-31 reset-enable control.
- `MISC_SEVERITY_CONTROL` stores severity selection for generic error events and PCIe parity errors.
- `MISC_RAS_CONTROL` controls RAS signaling outputs and interrupt/NMI/SCI/SMI routing knobs.
- `RAS_SCRATCH_0/1` are full-width software/hardware scratch registers.
- `*_ACTION_CONTROL` registers encode event reaction policy: APML error signaling, interrupt generation selection, link-disable enable, and sync-flood enable.

The header itself owns no mutable state. All state lives in device registers accessed by external code.

## Dependencies

Direct dependencies visible from repository search:

- `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c` includes `nbio/nbio_7_9_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` includes `nbio/nbio_7_9_0_sh_mask.h`.
- Companion offsets for registers in this area are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`; for example `regMISC_RAS_CONTROL` and `regErrEvent_ACTION_CONTROL` are defined there with base index metadata.

These macros also mirror similarly named fields in other NBIO generation headers such as `nbio_7_0_sh_mask.h`, `nbio_7_2_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, and `nbio_7_11_0_sh_mask.h`. That indicates this is part of an ASIC-versioned generated register-description family, not a hand-written local API.

## Risks And Invariants

- Boundary risk: the chunk starts after the beginning of `PARITY_ERROR_STATUS_UNCORR_GRP14` and ends before the body of `PCIE0PortBExtCorr_ACTION_CONTROL`. A per-file merge must combine adjacent chunk reports before making completeness claims for those register families.
- Register width invariant: all parity status groups are 32-bit one-bit maps. Any consumer iterating over IDs must cap at 32 bits and use unsigned 32-bit operations to avoid sign/overflow surprises around `0x80000000L`.
- Naming invariant: the macros use generated names with exact case and spelling, including mixed-case names such as `ParityNonFatal_ACTION_CONTROL` and `SyncFldOutputDis`. Callers depend on these exact token names.
- Missing-group ambiguity: corrected groups include `0..7` and `10..17`, while UCP groups include `0..7` and `10..12`; groups 8 and 9 are not visible. This should not be normalized by code generation or documentation unless the offset header confirms the hardware has no such groups.
- Counter spare bits: counter registers name bits 0-15 and bit 31 only. Bits 16-30 are unnamed/reserved in this chunk and should be preserved in read-modify-write sequences unless hardware documentation says otherwise.
- Action-control repetition: many event families share the same four fields and masks. Copy/paste or generator mistakes would be hard to detect by type checking because all definitions are numeric macros.

## Unresolved Cross-Chunk References

- `PARITY_ERROR_STATUS_UNCORR_GRP14` begins before line 25145. This chunk contains only `Id14..Id31` shifts and all `Id0..Id31` masks for that group.
- `PCIE0PortBExtCorr_ACTION_CONTROL` continues after line 27421. This chunk contains only `PCIE0PortBExtCorr_ACTION_CONTROL__APML_ERR_En__SHIFT`.
- Earlier chunks likely contain uncorrected parity status groups before `GRP14` and may establish whether `GRP17` or other uncorrected groups exist.
- Later chunks likely finish Port B action controls and may continue into additional PCIe ports or RAS action-control families.
- The exact semantics of `CORR` versus `UCP`, severity encodings for `ErrEventErrSev`/`PcieParityErrSev`, and `IntrGenSel` value meanings are not defined in this mask header; they require hardware documentation or consuming driver code.

# Chunk Research: chunk_b621e017a61d_0044

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 104512-106923

## Scope

This chunk is a generated AMD NBIO 7.2.0 shift/mask header slice. It contains only C preprocessor `#define` constants and register/address-block comments; there are no functions, structs, conditionals, loops, or executable statements.

The range starts inside `PARITY_ERROR_STATUS_UCP_GRP3`, after the first several `ParityErrDetected_Id*__SHIFT` definitions, and ends inside `RCC_EP_DEV0_3_EP_PCIE_RX_CNTL`, after the shift definitions but before its masks are complete. Within the requested range there are 2,150 visible `#define` lines and 242 visible comment/address-block lines.

The API convention is the generated AMD register-field convention:

- `REGISTER__FIELD__SHIFT` gives a field's starting bit.
- `REGISTER__FIELD_MASK` gives the packed field mask.
- Register-name comments such as `//MISC_RAS_CONTROL` or `//RCC_STRAP3_RCC_BIF_STRAP0` identify the register whose fields follow.
- `addressBlock:` comments identify generated register decode regions, but this header does not provide register addresses.

## APIs And Data Defined

The public API surface is a large set of macros for NBIO parity/RAS, BIF/BX, RCC strap, and RCC endpoint PCIe fields. These constants are intended to be paired with matching generated offset/register headers and AMDGPU register access helpers.

Major visible groups are:

- Parity status and counters: the tail of `PARITY_ERROR_STATUS_UCP_GRP3`, complete `PARITY_ERROR_STATUS_UCP_GRP4` through `_GRP7`, and `PARITY_COUNTER_UCP_GRP0` through `_GRP7`. The status groups map one bit per `ParityErrDetected_Id0` through `Id31`; the counters expose `ThresholdCounter` in bits 0-15 and `ResetEn` at bit 31.
- RAS severity/control and scratch state: `MISC_SEVERITY_CONTROL`, `MISC_RAS_CONTROL`, `RAS_SCRATCH_0`, and `RAS_SCRATCH_1`. These include severity selection, interrupt/link-disable/sync-flood output suppression, PCIe/SW NMI/SCI/SMI enables, and full-width scratch fields.
- RAS action-control registers: `ErrEvent_ACTION_CONTROL`, parity action controls, `PCIE0Port[A-G]*_ACTION_CONTROL`, and `NBIF1Port[A-C]*_ACTION_CONTROL`. Each action register uses the repeated field layout `APML_ERR_En`, `IntrGenSel`, `LinkDis_En`, and `SyncFlood_En`.
- Sync-flood, poison, and APML reporting: `SYNCFLOOD_STATUS`, `NMI_STATUS`, `POISON_ACTION_CONTROL`, `EGRESS_POISON_STATUS_LO/HI`, `EGRESS_POISON_MASK_LO/HI`, `EGRESS_POISON_SEVERITY_DOWN/UPPER`, `APML_STATUS`, `APML_CONTROL`, and `APML_TRIGGER`.
- `addressBlock: nbio_nbif0_bif_bx_pf_SYSPFVFDEC`: `BIF_BX_PF2_MM_INDEX`, `BIF_BX_PF2_MM_DATA`, and `BIF_BX_PF2_MM_INDEX_HI`, providing a memory-mapped index/data access window with offset and aperture fields.
- `addressBlock: nbio_nbif0_bif_bx_SYSDEC`: `BIF_BX2_PCIE_INDEX/DATA`, `BIF_BX2_PCIE_INDEX2/DATA2`, SBIOS scratch registers 0-3, BIOS scratch registers 0-15, BIF interrupt control registers for RLC/VCE/UVD, and graphics MMIO register CAM address/remap/control/completion fields.
- `addressBlock: nbio_nbif0_syshub_mmreg_syshubdec`: visible only as an empty address-block marker in this chunk.
- `addressBlock: nbio_nbif0_rcc_strap_BIFDEC1`: BIF-wide strap registers, device-port strap registers, and endpoint function strap registers for DEV0 EPF0/EPF1. These define feature straps for PCIe generation control, VGA/ROM apertures, error ignore behavior, PME, SWUS, DLF, PHY 16GT, margining, ACS/ATS/PASID/DPA/DSN/VC/AER, resize BAR, MSI/MSI-X, SR-IOV/VF aperture sizing, class/vendor/device IDs, FLR, atomic support, interrupt pin, AUX power, subsystem IDs, and GPUIOV/VSEC behavior.
- `addressBlock: nbio_nbif0_rcc_ep_dev0_BIFDEC1`: DEV0 endpoint PCIe controls including scratch, endpoint PCIe control, interrupt enable/status, RX controls, bus/config controls, TX LTR controls, F1 and F0 DPA power allocations, strap misc fields, DPA capability/latency/control, PME control, reserved register, TX control, requester ID, error control, and the beginning of RX control.

Some comment-only register names appear without visible field macros in this chunk, such as `RCC_STRAP3_RCC_DEV0_EPF1_STRAP7`, and `RCC_STRAP3_RCC_DEV0_EPF1_STRAP10` through `_STRAP12`.

## Control Flow

There is no local C control flow. The chunk influences runtime behavior only when included by driver code that uses the macros to compose, extract, or preserve hardware register fields.

Typical external flow is:

1. An AMDGPU/NBIO source file includes this generated sh/mask header with matching NBIO 7.2.0 offset/register definitions.
2. Register helper macros combine a register address with this chunk's `*_MASK` and `*__SHIFT` values.
3. Driver code performs MMIO or indirect register reads/writes.
4. Hardware state changes in NBIO RAS, BIF/BX, RCC strap, or endpoint PCIe logic.

The repeated `*_ACTION_CONTROL` layout creates a regular policy surface for many error sources: enable APML error signaling, select interrupt generation, enable link disable, and enable sync-flood behavior. The header does not encode which combinations are legal for a specific ASIC state.

## State And Data Effects

The chunk itself has no mutable software state and performs no reads or writes. It describes hardware state fields that are read or written elsewhere.

Visible hardware state categories include:

- Error observation state: parity-detected bits, sync-flood sources, NMI status, APML status, egress poison status, AER header log timer expiration, interrupt status, and function power/substate status.
- Error policy/configuration state: RAS severity, APML/NMI/sync-flood enables, PCIe/SW interrupt output enables, poison action and severity, per-port action controls, and endpoint error-reporting controls.
- Counter and threshold state: parity threshold counters and reset enables.
- Scratch/index/data windows: RAS scratch, SBIOS/BIOS scratch, BIF/BX PCIe index/data pairs, and PF2 MM index/data.
- Strap/configuration state: boot-time or strap-derived endpoint capabilities, PCIe generation behavior, feature enables, aperture sizing, class/vendor/device identifiers, power-management capabilities, SR-IOV/VF mapping, PASID/ATS/ACS/AER/DPA/DSN/VC support, MSI/MSI-X capabilities, and requester ID fields.
- Interrupt control state: RLC/VCE/UVD command/hang/VM-busy interrupt fields, endpoint PCIe interrupt enable/status bits, and per-source RAS action policies.
- PCIe link and transaction behavior: RX ignore controls, malformed atomic operations, LTR transmit settings, DPA power allocation/capability fields, PME service timing, TX ordering/no-snoop/TPH controls, and AER/error-message timing.

Names containing `STATUS`, `TIMER_EXPIRED`, `SCRATCH`, `INDEX`, or `DATA` should not be assumed writable or clearable just from this header. Names containing `MASK`, `CONTROL`, `STRAP`, `CNTL`, `En`, `Dis`, `TRIGGER`, or `ALLOC` are likely configuration or command fields, but access semantics and reset values are external.

## Dependencies

- This header depends on the C preprocessor and the file-level include guard outside this chunk.
- The constants must be used with matching NBIO 7.2.0 register offset/address definitions. This sh/mask file only defines bit positions and masks.
- Runtime users depend on AMDGPU register access helpers and hardware-specific NBIO/RAS/PCIe sequencing outside this file.
- The visible address-block comments tie the fields to generated register decode regions: `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`, `nbio_nbif0_bif_bx_SYSDEC`, `nbio_nbif0_syshub_mmreg_syshubdec`, `nbio_nbif0_rcc_strap_BIFDEC1`, and `nbio_nbif0_rcc_ep_dev0_BIFDEC1`.
- The RAS/action-control macros likely interact with wider AMDGPU RAS handling and APML/NMI/sync-flood policy code, but this chunk does not include call sites or semantic documentation.

## Risks And Invariants

- Numeric fidelity is the main invariant. These are generated hardware-contract values; a wrong shift or mask can silently program a different hardware bit while still compiling.
- Several fields use bit 31 masks such as `0x80000000L`. Consumers should use the existing unsigned register-width idioms to avoid signedness surprises on platforms where `long` handling matters.
- The action-control and RAS fields can request severe hardware behavior such as sync-flood, link disable, NMI/SMI/SCI, APML signaling, or interrupt suppression. Misuse can turn recoverable errors into disruptive events or hide serious faults.
- Strap fields describe endpoint capabilities and identity. Treating strap macros like ordinary runtime knobs can conflict with hardware latching, firmware expectations, PCI configuration space, or SR-IOV/VF layout.
- Many register families are highly repetitive across ports, functions, groups, and severity classes. Copy/paste mistakes can target the wrong port or function while still using a valid macro name with the same bit layout.
- Status, mask, severity, control, trigger, and scratch registers all use the same macro style. This header does not indicate read-only, write-one-to-clear, sticky, latched, reserved, or reset-default semantics.
- The chunk contains generated empty/comment-only register sections. Parsers should tolerate register comments without following shift/mask pairs.

## Unresolved Cross-Chunk References

- Lines before 104512 contain the `//PARITY_ERROR_STATUS_UCP_GRP3` comment and the first shift definitions for `ParityErrDetected_Id0` through `Id19`; this chunk starts at `Id20__SHIFT` and includes all visible masks for group 3.
- Earlier chunks likely contain parity status groups before `UCP_GRP3` and any address definitions or address-block marker that introduced this RAS region.
- `RCC_EP_DEV0_3_EP_PCIE_RX_CNTL` continues after line 106923. This chunk includes its shifts through `RX_TPH_DIS__SHIFT` and only the first mask line appears immediately after the requested range.
- Absolute register addresses, reset values, legal value enums, read/write permissions, and hardware sequencing rules are not present in this sh/mask slice.
- Equivalent RCC strap and endpoint fields for other devices/functions/ports may be outside this requested range; this chunk alone cannot establish whether DEV0 EPF0/EPF1 layouts are complete or mirrored for other endpoints.

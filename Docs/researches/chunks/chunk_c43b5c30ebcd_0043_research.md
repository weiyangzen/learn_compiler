# Chunk Research: chunk_c43b5c30ebcd_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 102097-104511

## Scope

This chunk is a middle slice of the generated NBIO 7.2.0 shift/mask header for AMDGPU. It contains C preprocessor definitions for register bitfield shifts and masks. The content is data-only: there are no functions, structs, enums, inline helpers, or executable statements.

The requested range starts inside the `NP_DMA_DROPPED_LOG_LOWER` register definition, covers complete groups for NP DMA upper dropped-log bits, PCIe VDM controls, XBAR port stall controls, fast register apertures, scratch registers, trap capture/match machinery, secondary-bus bridge/configuration registers, MCA SMN interrupt fields, and the start of NB RAS parity-control/status fields. It ends inside the `PARITY_ERROR_STATUS_UCP_GRP3` definition.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk has 2,174 visible `#define` lines and 235 visible register/comment markers, including address-block comments.
- The first eight lines are only the high-bit masks for `NP_DMA_DROPPED_LOG_LOWER` bits 24-31; the corresponding low-bit shifts/masks are before this range.
- `NP_DMA_DROPPED_LOG_UPPER` provides one-bit shift/mask definitions for bits 0-31, completing the upper half of an NP DMA dropped-log bitmap.
- `PCIE_VDM_NODE0_CTRL4`, `PCIE_VDM_CNTL2`, and `PCIE_VDM_CNTL3` define fields for VDM bus-range/node presence and MCTP/APMTP master validity/ID selection.
- `STALL_CONTROL_XBARPORT0_0` through `STALL_CONTROL_XBARPORT6_1` define request and response stall enable fields for virtual channels 0-5 and 7 on XBAR ports 0-6. Each field is a two-bit lane placed at nibble-like offsets.
- `FASTREG_BASE_ADDR_*` and `FASTREGCNTL_BASE_ADDR_*` define MMIO enable, lock, and base-address bit slices for fast-register and fast-register-control apertures.
- `SCRATCH_4` and `SCRATCH_5` are full 32-bit scratch-field macros.
- `TRAP_STATUS`, `TRAP_REQUEST*`, `TRAP_RESPONSE*`, and `TRAP0_*` through `TRAP15_*` define the trap request/response payload fields and 16 programmable trap comparators with enable, address, command, address-mask, command-mask, and cross-trigger fields.
- `SB_*` registers define secondary-bus bridge fields: command bits, subordinate bus numbers, I/O and memory windows, prefetch windows, IRQ bridge control, extended bridge control, PMI state, slot power limits, CRS visibility, and ARI forwarding.
- `MCA_SMN_INT_*` defines SMN interrupt request address, MCM address, aperture ID, and MCA cross-trigger fields.
- The RAS/parity area starts after address-block comments for `nbio_iohub_mca_iohc_mca_map`, `nbio_iohub_nb_security_security_cfgdec`, and `nbio_iohub_nb_rascfg_ras_cfgdec`. It defines parity thresholds, parity error injection selectors, severity controls, global RAS status, uncorrectable/corrected/UCP parity error status bitmaps, and corrected parity counters.

## Control Flow

There is no runtime control flow in this chunk. These constants influence control flow indirectly when driver code includes the generated NBIO headers and uses register-access macros to compose read/modify/write operations.

The typical consuming flow is:

1. An NBIO or RAS implementation includes this `*_sh_mask.h` header together with the matching `nbio_7_2_0_offset.h`.
2. Driver code names a hardware register field and uses the generated `__SHIFT` and `_MASK` constants in token-pasted helper macros.
3. Helpers read an MMIO or SMN register, clear the target mask, shift the new field value into position, and write the updated register back.
4. For status paths, helpers read the register and test masked bits to decide whether to log, classify, clear, or escalate hardware errors.

The trap and RAS definitions are especially control-sensitive because their consumers can enable trap comparators, inject parity errors, or classify parity/RAS status as corrected, uncorrected, nonfatal, fatal, SERR, NMI, SCI, or SMI events.

## State And Data Effects

- This chunk itself has no mutable state and performs no hardware access.
- Its constants describe mutable hardware state owned by the NBIO/IOHUB block: PCIe VDM routing, XBAR stall policy, fast-register MMIO windows, scratch storage, trap request/response capture, secondary-bus bridge windows, MCA SMN interrupt mapping, and RAS parity status/control.
- `*_MASK` constants are intended to preserve unrelated bits during register updates. A wrong mask can corrupt neighboring fields even if the target field value is correct.
- `__SHIFT` constants define the encoding/decoding position for each field. A wrong shift can silently write plausible values to the wrong bit positions.
- RAS status bitmaps use repeated `ParityErrDetected_Id0..Id31` layouts. Each group maps up to 32 parity source IDs, and consumers must preserve the group/type distinction between uncorrectable, corrected, and uncontained parity status.
- Corrected parity counters `PARITY_COUNTER_CORR_GRP0..GRP7` expose 16-bit count fields and likely feed threshold or diagnostic logic outside this chunk.

## Dependencies

- The matching offset header is expected to provide register addresses for these field definitions: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`.
- Consumers depend on AMDGPU register helper macros and conventions such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32`, `WREG32`, SMN/MMIO access helpers, and generated `*_MASK`/`__SHIFT` token naming.
- The register semantics belong to NBIO 7.2.0 hardware and adjacent IOHUB/RAS/MCA blocks. The header does not encode reset values, access permissions, write-one-to-clear behavior, privilege requirements, or side effects.
- The `TRAP*` fields depend on surrounding trap-control code that configures address/command matching and consumes trap request/response data.
- The RAS/parity fields depend on AMDGPU RAS handling code that classifies parity errors, controls injection, and maps group/id bits to hardware units.
- The chunk is generated; the authoritative register database or generator is outside this source range.

## Risks And Invariants

- The main invariant is exact generated bitfield fidelity. Any numeric change to a shift or mask can cause incorrect MMIO/SMN programming without a compiler error.
- The chunk is not a syntactically meaningful standalone hardware contract because it starts and ends in the middle of register definitions.
- Field-name spelling is part of the API. Token-pasting consumers require exact register and field names, including mixed-case names such as `VdmP2pMode`, `MCTPMasterID`, `TrapReqPassPW`, and `ParityErrDetected_Id*`.
- The XBAR stall-control blocks repeat a highly regular pattern across ports and request/response halves. Copy/paste or generator drift that changes only one port can be hard to notice in review.
- Trap comparator definitions repeat across 16 instances. Instance number, address field, command field, and mask field must stay aligned; a mismatched `TRAPn_*` macro can program the wrong comparator.
- `FASTREG_BASE_ADDR_LO` uses a base low slice starting at bit 20, while `FASTREGCNTL_BASE_ADDR_LO` uses a slice starting at bit 12. Treating these similarly would produce the wrong aperture alignment.
- RAS/parity status groups intentionally repeat identical bit layouts. Duplicate mask values across groups are expected, but duplicate macro names or shifted group numbering would be a serious error.
- Error-injection fields in `PARITY_CONTROL_1` include trigger and inject-allow bits. Misprogramming these fields could cause deliberate parity injection rather than passive status handling.
- The header does not document access type. Consumers must know externally whether status bits are read-only, sticky, write-one-to-clear, or require ordering around interrupt handling.

## Unresolved Cross-Chunk References

- Lines before 102097 contain the beginning of `NP_DMA_DROPPED_LOG_LOWER`, including shifts and masks for bits 0-23.
- Lines after 104511 contain the rest of `PARITY_ERROR_STATUS_UCP_GRP3`, including remaining shifts and masks, and likely later UCP groups and subsequent NBIO register fields.
- Register offsets for every field in this chunk are outside this file and must be resolved through the matching NBIO 7.2.0 offset header.
- The code that reads/writes these fields is outside the chunk, so actual runtime paths, locking, clear semantics, and error-reporting behavior cannot be verified here.
- The mapping from RAS parity group/id bits to named hardware subblocks is not visible in this generated mask slice.
- Reset values, legal field encodings, and hardware side effects require the generator metadata or hardware register specification, neither of which is present in this range.

# Chunk Research: chunk_bc63a7d99381_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`
Line range: 7296-8937

## Scope

This chunk is a generated-style register field header segment for AMD VCN 4.0.0. It contains only preprocessor constants: `*_SHIFT` bit positions and `*_MASK` values for register fields. There are no functions, structs, enums, storage objects, direct I/O operations, or executable control flow in this range.

The range begins mid-register at `UVD_LMI_MMSCH_NC2_64BIT_BAR_LOW__BITS_31_0_MASK`, continues through MMSCH/LMI, context-indirect, LMI adapter indirect, UMSCH, MES, and hypervisor VMID register field definitions, and ends with `VCN_MES_MDBOUND_HI` plus the file-closing `#endif`.

## APIs and Register Groups

The public API surface is the macro naming contract used by AMDGPU register programming code:

- `REGISTER__FIELD__SHIFT` gives the least-significant bit offset for a field.
- `REGISTER__FIELD_MASK` gives the already-positioned field mask.
- Most field values are 32-bit masks with an `L` suffix; several full-register data fields use `0xFFFFFFFFL`.

Major groups in this chunk:

- `UVD_LMI_MMSCH_NC*_64BIT_BAR_*`, `UVD_LMI_MMSCH_NC_VMID`, `UVD_LMI_MMSCH_CTRL`, `UVD_MMSCH_LMI_STATUS`, and `VCN_RAS_CNTL_MMSCH` define MMSCH non-cacheable BAR halves, per-channel VMIDs, coherency/VM/drop/swap controls, clean status bits, and RAS control bits.
- `addressBlock: uvdctxind` covers context-indirect clock/memory power controls, software scratch registers, and IH semaphore fields. `UVD_CGC_MEM_CTRL`, `UVD_CGC_MEM_DS_CTRL`, and `UVD_CGC_MEM_SD_CTRL` expose light sleep, deep sleep, and shutdown enables for LMI, MPC, MPRD, WCB, UDEC subblocks, SYS, VCPU, MIF, LCM, MMSCH, and MPC1.
- `UVD_SW_SCRATCH_00` through `UVD_SW_SCRATCH_15` are full 32-bit scratch fields.
- `UVD_IH_SEM_CTRL` exposes semaphore request/grant/failure, auto-release, and soft-reset fields.
- `addressBlock: lmi_adp_indirect` covers LMI CRC registers, swap controls, and memcheck interrupt enable/status/ack definitions.
- `UVD_MEMCHECK_*` and `UVD_MEMCHECK2_*` define error interrupt fields for SYS and VCPU paths. The first set covers RE/IT/MP/DB/DBW/CM/MIF/VCPU/SRE and selected read errors; the second set carries additional read/error channels such as CM_RD, DB_RD, MIF_RD, IDCT_RD, MPC_RD, LBSI_RD, RBC_RD, BSP2/BSP3, SCLR/SCLR2, and PREF.
- `VCN_UMSCH_*` and `UVD_UMSCH_*` define UMSCH MES UTCL1 behavior, busy status, ring buffer base/size/pointers, master interrupt control, IH context, clock gating, memory power controls, internal register violation reporting, GPUVM force bits, debug indexing/data, UTCL2/TCIU debug status, and MES reset.
- `VCN_MES_*` defines MES boot/interrupt vectors, MES control, pipe priority, scratch access, RISC-V-like machine state registers, instruction/data cache controls, time/cycle counters, identity registers, general-purpose low/high register pairs, local aperture/base/mask registers, perf counter control, pending interrupts, privilege level and violation status, interrupt data slots 16-31, data-cache aperture table entries 0-15, instruction/data base and bound registers, and cache policy/VMID controls.
- `VCN_HYP_ME1_PIPE*_VMID_CNTL` defines hypervisor-visible VMID allowed/default fields for ME1 pipes 0 and 1.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time inclusion:

1. A C translation unit includes this header, usually alongside address-offset headers for the same ASIC.
2. Driver code combines these shift/mask constants with register offsets and MMIO/indirect-register helpers.
3. Preprocessor substitution provides field positions for read-modify-write sequences, status polling, interrupt acknowledgment, cache operations, VMID setup, and reset/clock-gating control.

The only conditional/preprocessor structure visible here is the closing `#endif` at the end of the file. The opening include guard is outside this chunk.

## State Represented

This chunk describes hardware state, not software-owned memory state.

- Address and aperture state: BAR low/high halves, MES instruction/data base and bound registers, local aperture registers, local instruction/scratch apertures, and 16 data-cache aperture base/mask/control triplets.
- VM and privilege state: MMSCH NC VMIDs, MES IC/DC VMIDs, hypervisor pipe VMID allowed/default fields, privilege level, GRBM privilege level, and violation status fields.
- Power and clock state: CGC controls, memory light/deep/shutdown enables, dynamic clock ramp bits, UMSCH clock gating and memory power control fields.
- Interrupt and error state: memcheck enable/status/ack fields, UMSCH system interrupt enable/status/ack/source bits, MES interrupt registers, pending interrupt register, and IH control/context fields.
- Processor/MES execution state: program counter start, interrupt vector/routine start, MES control halt/step/reset/active bits, machine status/exception/pending-interrupt registers, cycle/time/instret counters, identity registers, scratch and general-purpose register windows.
- Debug and diagnostics state: LMI CRC registers, UMSCH debug index/data, internal register violation reporting, MES debug interrupt instruction pointer, perf counter select, and header dump.

## Dependencies

This header segment depends on consumers knowing:

- The corresponding register address definitions, typically from the matching `vcn_4_0_0_offset.h` or related ASIC offset headers.
- AMDGPU MMIO and indirect register access helpers that apply these masks and shifts.
- The register programming sequence for VCN, UMSCH, MMSCH, and MES blocks; these macros alone do not define valid ordering.
- Hardware semantics for write-one-to-clear or write-one-to-ack status fields. The macro names distinguish `*_STAT`, `*_STATUS`, and `*_ACK`, but the header does not encode access type.
- Existing AMDGPU conventions for composing field values, such as masking and shifting values before register writes.

## Risks and Edge Cases

- The chunk begins in the middle of the `UVD_LMI_MMSCH_NC2_64BIT_BAR_LOW` definition group; the matching comment and shift define are in the previous chunk. A merged report must not infer that the register has only a mask.
- Many full-width fields use `0xFFFFFFFFL`. On unusual build targets where `long` width or signedness assumptions matter, consumers should still treat these as 32-bit register masks.
- Several registers are split into low/high halves with different alignment masks, for example MES IC base low starts at bit 12, DC/local base lows start at bit 16, and high halves often expose only 16 or 30 bits. Incorrect pairing can silently corrupt addresses.
- Status and ack registers have nearly identical field layouts. Using `*_ACK` masks when reading status, or writing status masks directly without understanding write semantics, can drop or fail to clear hardware events.
- `UVD_MEMCHECK_SYS_INT_EN` enable bits do not map one-to-one with every low/high status bit; status and ack registers often split a single enable domain into low/high error bits.
- `UVD_MEMCHECK2_SYS_INT_*` and `UVD_MEMCHECK2_VCPU_INT_*` share field names but not all mask positions. For example SYS and VCPU variants place BSP/SCLR/PREF bits differently, so code should not reuse masks across register families by field-name similarity.
- `VCN_MES_DC_OP_CNTL` contains both `DEPRECATED` and misspelled `DEPRACATED` fields. Consumers must preserve the exact macro spelling used by the generated header.
- Ring buffer fields `VCN_UMSCH_RB_SIZE`, `VCN_UMSCH_RB_RPTR`, and `VCN_UMSCH_RB_WPTR` all expose a field named `WPTR`; this may be generated nomenclature rather than semantic clarity and should be cross-checked against address/register docs before interpreting size or read-pointer state.
- Control bits such as `MES_HALT`, `MES_STEP`, pipe reset/active flags, cache invalidate/prime controls, and UMSCH reset/force bits can affect live firmware execution. Register writes require sequencing outside this header.

## Unresolved Cross-Chunk References

- The opening include guard and earlier register definitions are outside this range; this chunk only shows the closing `#endif`.
- The prior chunk contains the start of `UVD_LMI_MMSCH_NC2_64BIT_BAR_LOW` and likely earlier MMSCH NC BAR definitions for channels before NC2.
- The associated offset/address header is required to map these shift/mask macros to actual MMIO addresses.
- Runtime users of these macros are outside this file; identifying exact initialization, interrupt handling, reset, and cache-control call sites requires searching AMDGPU VCN 4.0.0 implementation files.
- Access semantics for ack/status/clear, reserved bits, reset values, and legal programming order are not present in this generated mask header and must come from hardware documentation or driver usage patterns in other chunks/files.

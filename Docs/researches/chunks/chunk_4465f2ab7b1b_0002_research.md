# Chunk Research: chunk_4465f2ab7b1b_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h`
Line range: 2278-4740

## Scope

This chunk is a generated AMDGPU VCN 4.0.5 register bitfield header slice. It contains C preprocessor `#define` constants for register field shifts and masks only; it defines no functions, structs, enums, storage, or executable logic.

The range starts inside the `SAOE_SUVD_CGC_CTRL` register definition, covers a large set of UVD/SUVD clock-gating, interrupt, command, ring-buffer, VCPU, MPC, RBC, semaphore, and LMI register fields, and ends at `UVD_LMI_PERFMON_COUNT_HI`. The next register, `UVD_LMI_ADP_SWAP_CNTL`, begins immediately after this chunk.

## APIs And Constants

The public surface in this chunk is the macro namespace consumed by AMDGPU VCN driver code through normal C includes. Each register field is exposed as:

- `<REGISTER>__<FIELD>__SHIFT`, the bit offset for packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`, the mask for isolating the field in a 32-bit register value.

Major groups visible in this range:

- `SAOE_SUVD_CGC_CTRL` tail and complete `SCM_`, `SDB_`, `SIT0_NXT_`, `SIT1_NXT_`, `SIT2_NXT_`, `SIT_`, `SMPA_`, `SMP_`, `SRE_`, `UVD_MPBE0_`, `UVD_MPBE1_`, and `UVD_SUVD_CGC_CTRL` clock-gating controls. These define mode bits for decode/encode sub-blocks such as `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `SCLR`, `UVD_SC`, `ENT`, `IME`, `SITE`, `EFC`, `SAOE`, `SMPA`, `MPBE0/1`, AV1 blocks, `MPC1`, `AVM_0/1`, and FBC/CDEFE clocks.
- `UVD_CGC_CTRL3`, `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_STATUS`, and `UVD_SUVD_CGC_STATUS2` clock-control/status masks for core, decode, encode, LMI, MPC, VCPU, MMSCH, and codec-specific activity bits.
- `UVD_GPCOM_*` command/data registers for host/firmware command exchange, including `CMD_SEND`, command payload, command source, and full-width data registers.
- Interrupt enable/status/ack macros for `UVD_VCPU_INT_*`, `UVD_SUVD_INT_*`, `UVD_SUVD_INT_*2`, `UVD_SYS_INT_*`, and `UVD_MASTINT_EN`. These cover PIF address errors, semaphore timeouts, ring-buffer software interrupts, RBC privilege faults, LBSI/UDEC/SUVD/LMI/MIF events, firmware driver messages, AVM events, and master interrupt gates.
- Decode/job/ring-buffer programming registers such as `UVD_JOB_DONE`, `UVD_JOB_START`, `UVD_CBUF_ID`, `UVD_CONTEXT_ID*`, `UVD_RB_BASE_*`, `UVD_RB_SIZE*`, `UVD_OUT_RB_*`, `UVD_AUDIO_RB_*`, `UVD_RB_ARB_CTRL`, and `UVD_RBC_*`.
- Video decode parameter and scratch registers such as `UVD_YBASE`, `UVD_UVBASE`, `UVD_PITCH`, `UVD_WIDTH`, `UVD_HEIGHT`, `UVD_PICCOUNT`, `UVD_MPEG2_*`, `UVD_MPRD_INITIAL_XY`, buffer-base/size registers, `UVD_SCRATCH_NP`, and `UVD_GP_SCRATCH0` through `UVD_GP_SCRATCH23`.
- Control/reset registers including `UVD_STATUS`, `UVD_CNTL`, `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_VCPU_CNTL`, `UVD_MPC_CNTL`, `UVD_RBC_RB_CNTL`, `UVD_SEMA_CNTL`, `UVD_ENGINE_CNTL`, `UVD_LMI_CTRL`, and `UVD_LMI_CTRL2`.
- Address-block sections explicitly marked by comments: `uvd_ecpudec`, `uvd_uvd_mpcdec`, `uvd_uvd_rbcdec`, and `uvd_lmi_adpdec`.
- VCPU cache and non-cache aperture macros for offsets, sizes, VMIDs, indirect access, trace, PRID, run/stall, reset, abort, clock enable, timeout, and command-interface reset controls.
- MPC memory/cache and performance macros including byte-swap controls for reference slots, luma/chroma search/hit counters, mux/ALU set controls, pitch, performance counters, and indirect index/data registers.
- RBC command processor/ring-buffer macros for IB size, ring control, read-pointer address, VCPU access, urgent read priority, write-pointer polling, buffer status, and swap controls.
- Semaphore macros for command, 48-bit split address fields, timeout status/clear, and signal/wait timeout counters.
- LMI ADP 64-bit BAR low/high register macros for many engines and clients: RE, IT, MP, CM, DB, DBW, IDCT, MPRD S0/S1, MPC, RBC RB/IB, LBSI, VCPU non-cache/cache regions, CENC, SRE, MIF GPGPU/current/ref/DBW/CM coloc/BSP/BSD/SCLR/image-paste/privacy channels, plus `UVD_LMI_SPH_64BIT_BAR_HIGH`.
- LMI arbitration, VMID, latency, sideband/status, urgent, coherency, reset, clean/idle status, and performance-monitor macros through `UVD_LMI_PERFMON_COUNT_HI`.

## Control Flow

There is no runtime control flow in this chunk. Compile-time inclusion flow is linear: including this header makes the shift/mask macros available to C code that programs VCN registers.

The implied driver control flow that consumes these constants is outside the chunk:

- Power-management paths compose clock-gating and clock-status values from the `*_CGC_*` macros.
- Firmware communication paths write `UVD_GPCOM_*` command/data registers and poll or route status bits.
- Interrupt paths configure enable bits, inspect status bits, and write matching ack bits.
- Ring-buffer setup paths program base, size, write-pointer polling, swap, and arbitration registers.
- Reset/resume paths assert/deassert soft reset and block reset bits, then wait on status and clean/idle bits.
- VCPU boot paths program cache/non-cache apertures, VMIDs, VCPU control, and trace/indirect access registers.
- LMI paths program memory aperture BARs, coherency, urgency, arbitration, latency/perfmon, and clean/idle status registers.

## State And Data Effects

The macros themselves have no state. They are numeric constants that shape MMIO read/modify/write operations elsewhere.

Hardware state represented by this chunk includes:

- Clock-gating mode and status state for UVD/SUVD sub-blocks and codec-specific engines.
- Interrupt routing, enable, pending status, and acknowledgement state for VCPU, system, and SUVD interrupt domains.
- Ring-buffer and indirect-buffer memory state, including base addresses, sizes, polling addresses, read/write pointer status, and swap settings.
- VCPU memory aperture state, cache/non-cache region sizing, VMID assignment, run/stall/reset/abort controls, trace state, and indirect register access.
- Decode parameter state for surfaces, picture dimensions, MPEG2 controls, buffer locations, scratch registers, and context IDs.
- Semaphore request/address/timeout state used for synchronization with firmware or memory clients.
- LMI memory-interface state including many 64-bit BARs split into low/high registers, coherency enables, MC/UMC urgency controls, request throttling, CRC controls, block resets, status clean bits, latency counters, and performance counters.

Because masks encode hardware field widths, they also define data constraints. Examples include 4-bit VMIDs, 21-bit cache/non-cache sizes, 24/21-bit split semaphore address components, 2-bit swap selectors, and full-width 32-bit data/BAR low/high fields.

## Dependencies

This header depends on the surrounding AMDGPU register-definition generation scheme:

- Register address macros are not defined in this chunk; this `_sh_mask.h` file must be paired with the corresponding register-offset header for actual MMIO addresses.
- Consumers normally use AMDGPU helper macros/functions such as register read/write wrappers, field set/get helpers, and ASIC-specific VCN initialization code. Those consumers are outside this range.
- The exact semantics of field values, not just positions, come from AMD hardware register specifications and driver code. This chunk only supplies bit positions and masks.
- The chunk relies on C preprocessor macro naming stability. Any generated-code consumer using token concatenation or explicit macro names depends on these exact register and field spellings.
- Address-block comments indicate generated provenance for `uvd_ecpudec`, `uvd_uvd_mpcdec`, `uvd_uvd_rbcdec`, and `uvd_lmi_adpdec`, but the address block definitions and base addresses are external.

## Risks And Invariants

- The range begins mid-register. `SAOE_SUVD_CGC_CTRL` shift definitions for earlier fields are above line 2278, while this chunk contains only its final shifts and all masks. A standalone interpretation would miss part of that register.
- Shift/mask pairs must remain consistent. A wrong shift or mask can silently program the wrong hardware bit, causing hangs, missed interrupts, broken firmware boot, memory corruption, or incorrect power state.
- Many enable/status/ack registers mirror the same field layout across domains. Driver code typically assumes that enable/status/ack masks match; generated drift between paired registers would break interrupt handling.
- Reset and clock-gating fields are high-risk because they affect live hardware blocks. Misusing `UVD_SOFT_RESET*`, `UVD_MMSCH_SOFT_RESET`, `UVD_VCPU_CNTL`, `UVD_MPC_CNTL`, `UVD_RBC_RB_CNTL`, or LMI reset fields can leave the VCN engine wedged.
- Ring-buffer and BAR fields carry DMA-visible addresses. Incorrect use of base low/high, size, swap, VMID, or coherency masks can direct firmware or hardware clients to the wrong memory.
- Several field names expose reserved or filler areas, such as `FILL_*` and `RFU`. Consumers should avoid treating reserved bits as stable controls unless validated by the hardware specification.
- Some fields are multi-bit counters or selectors rather than booleans. Code that treats masks like `*_CMD_MASK`, `*_INT_OVERRUN_MASK`, `*_PRB_TIMEOUT_VAL_MASK`, `*_CRC_SEL_MASK`, or latency/perfmon fields as single-bit flags would be incorrect.
- Many 64-bit addresses are split into independent low/high 32-bit registers. Callers must preserve ordering and atomicity requirements from the hardware programming sequence, which are not encoded by these macros.
- The macros use `L`-suffixed constants. On kernel-supported C targets this is normal, but consumers should still use unsigned-width-safe operations when composing 32-bit register values.

## Unresolved Cross-Chunk References

- The start of `SAOE_SUVD_CGC_CTRL` is before line 2278, so the complete set of its shift macros must be resolved from the previous chunk.
- `UVD_LMI_ADP_SWAP_CNTL` begins at line 4741, immediately after this range. This chunk ends before the LMI ADP swap-control masks and should not be treated as the end of the LMI ADP register block.
- Register offset/address definitions for every register named here are outside this chunk, likely in the paired VCN 4.0.5 offset header.
- The driver code that consumes these macros, including VCN firmware boot, ring setup, interrupt handling, power management, virtualization, reset, and LMI programming paths, is outside the requested range.
- Field value enumerations and required programming sequences are not present. This chunk identifies bit positions and widths, but not legal values, reset defaults, write-one-to-clear behavior, ordering requirements, or polling timeouts.
- The generated source of this header is not visible here. Any regeneration fixes must be made in the generator or register database, not inferred from this output slice alone.

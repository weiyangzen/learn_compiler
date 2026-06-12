# Chunk Research: chunk_b2a1e721a73f_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`  
Line range: 2277-4742

## Scope And Role

This chunk is part of the generated AMD VCN 4.0.0 register field header. It exports C preprocessor constants for register bit shifts and masks, not executable code. The visible contract is a large set of `#define` names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers include AMDGPU/VCN driver code that constructs, decodes, or tests MMIO register values using the companion register-offset headers. The chunk does not define register addresses; it defines field layout within registers.

The chunk begins in the middle of `SCM_SUVD_CGC_CTRL` and ends in the middle of `UVD_LMI_SPH`, so both boundaries require cross-chunk context for complete per-register coverage.

## API Surface

The public API is the macro namespace for VCN/UVD register fields. Major groups visible in this chunk include:

- Sub-UVD clock-gating control macros: `SCM_SUVD_CGC_CTRL`, `SDB_SUVD_CGC_CTRL`, `SIT0_NXT_SUVD_CGC_CTRL`, `SIT1_NXT_SUVD_CGC_CTRL`, `SIT2_NXT_SUVD_CGC_CTRL`, `SIT_SUVD_CGC_CTRL`, `SMPA_SUVD_CGC_CTRL`, `SMP_SUVD_CGC_CTRL`, `SRE_SUVD_CGC_CTRL`, `UVD_MPBE0_SUVD_CGC_CTRL`, `UVD_MPBE1_SUVD_CGC_CTRL`, and `UVD_SUVD_CGC_CTRL`.
- VCN/UVD global clock, reset, and status fields: `UVD_CGC_CTRL3`, `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_STATUS`, `UVD_SUVD_CGC_STATUS2`, `UVD_STATUS`, `UVD_ENC_PIPE_BUSY`, `UVD_FW_POWER_STATUS`, `UVD_CNTL`, `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, and `UVD_WIG_CTRL`.
- Host/firmware command and mailbox fields: `UVD_GPCOM_VCPU_DATA0`, `UVD_GPCOM_VCPU_DATA1`, `UVD_GPCOM_SYS_CMD`, `UVD_GPCOM_SYS_DATA0`, `UVD_GPCOM_SYS_DATA1`, `UVD_GPCOM_VCPU_CMD`, `UVD_DRV_FW_MSG`, and `UVD_FW_DRV_MSG_ACK`.
- Interrupt enable/status/ack/route fields: `UVD_VCPU_INT_EN`, `UVD_VCPU_INT_STATUS`, `UVD_VCPU_INT_ACK`, `UVD_VCPU_INT_ROUTE`, `UVD_SUVD_INT_EN`, `UVD_SUVD_INT_STATUS`, `UVD_SUVD_INT_ACK`, `UVD_ENC_VCPU_INT_EN`, `UVD_ENC_VCPU_INT_STATUS`, `UVD_ENC_VCPU_INT_ACK`, `UVD_MASTINT_EN`, `UVD_SYS_INT_EN`, `UVD_SYS_INT_STATUS`, `UVD_SYS_INT_ACK`, plus secondary variants `UVD_VCPU_INT_STATUS2`, `UVD_VCPU_INT_ACK2`, `UVD_VCPU_INT_EN2`, `UVD_SUVD_INT_STATUS2`, `UVD_SUVD_INT_EN2`, and `UVD_SUVD_INT_ACK2`.
- Ring-buffer, context, and decode-control fields: `UVD_RB_BASE_LO/HI`, `UVD_RB_SIZE`, numbered `UVD_RB_*2..4`, `UVD_OUT_RB_*`, `UVD_AUDIO_RB_*`, `UVD_RB_ARB_CTRL`, `UVD_CONTEXT_ID`, `UVD_CONTEXT_ID2`, `UVD_CTX_INDEX`, `UVD_CTX_DATA`, `UVD_CXW_*`, `UVD_JOB_DONE`, `UVD_JOB_START`, `UVD_NO_OP`, `UVD_CBUF_ID`, MPEG2/picture controls, and scratch registers `UVD_GP_SCRATCH0..23`.
- VCPU cache/control fields under address block comment `uvd0_ecpudec`: `UVD_VCPU_CACHE_OFFSET0..8`, `UVD_VCPU_CACHE_SIZE0..8`, `UVD_VCPU_NONCACHE_OFFSET0..1`, `UVD_VCPU_NONCACHE_SIZE0..1`, `UVD_VCPU_CNTL`, `UVD_VCPU_PRID`, `UVD_VCPU_TRCE`, `UVD_VCPU_TRCE_RD`, `UVD_VCPU_IND_INDEX`, and `UVD_VCPU_IND_DATA`.
- MPC decoder fields under `uvd0_uvd_mpcdec`: `UVD_MP_SWAP_CNTL`, `UVD_MP_SWAP_CNTL2`, luma/chroma search and hit registers, `UVD_MPC_CNTL`, pitch, mux, ALU, perf, and indirect-index/data fields.
- RBC decoder and semaphore fields under `uvd0_uvd_rbcdec`: `UVD_RBC_IB_SIZE`, `UVD_RBC_RB_CNTL`, `UVD_RBC_RB_RPTR_ADDR`, `UVD_RBC_VCPU_ACCESS`, `UVD_FW_SEMAPHORE_CNTL`, `UVD_RBC_*WPTR*`, `UVD_SEMA_*`, `UVD_ENGINE_CNTL`, `UVD_RBC_BUF_STATUS`, and `UVD_RBC_SWAP_CNTL`.
- LMI/ADP memory-interface fields under `uvd0_lmi_adpdec`: many 64-bit BAR low/high register field macros, `UVD_ADP_ATOMIC_CONFIG`, `UVD_LMI_ARB_CTRL2`, `UVD_LMI_VCPU_CACHE_VMIDS_MULTI`, `UVD_LMI_VCPU_NC_VMIDS_MULTI`, latency counter/control registers, and the beginning of `UVD_LMI_SPH`.

Most single-word registers expose one full-width field, for example `__DATA__SHIFT 0x0` with `__DATA_MASK 0xFFFFFFFFL`, while packed control/status registers expose multiple narrow fields.

## Control Flow

There is no runtime control flow in this chunk. Inclusion is compile-time only:

1. A C source or another AMDGPU header includes this generated header.
2. Driver code references a field macro while preparing a register write, masking a read value, or testing status bits.
3. The C preprocessor substitutes the numeric shift or mask literal.
4. The compiler sees only arithmetic/constants in the consuming source.

The implicit flow is register-programming flow in consumers. For example, command/mailbox macros define fields used for host-to-VCPU messages, interrupt macros define fields used by interrupt enable/status/ack code, and ring/VCPU/LMI macros define the layout for queue, firmware, and memory-interface setup. This chunk itself does not sequence those operations.

## State Model

The chunk has no C variables, structs, storage, or mutable state. It represents hardware state layout:

- CGC and reset fields model clock-gating, clock status, reset, and power-state bits.
- Interrupt fields model enable, status, acknowledgment, routing, and master interrupt state.
- Ring-buffer fields model base addresses, sizes, write-pointer polling, arbitration, and swap/byte-order configuration.
- VCPU cache and non-cache fields model firmware-visible memory regions and VCPU control/status bits.
- MPC/RBC fields model decode pipeline buffering, indirect access, semaphore, and command submission register layouts.
- LMI BAR fields model 64-bit memory base-address register pairs by splitting low 31:0 and high 63:32 portions.
- VMID and latency fields model memory access identity and performance/latency monitoring state.

Because these are bit definitions for memory-mapped hardware registers, correctness depends on exact alignment with the VCN 4.0.0 hardware specification and the companion address headers.

## Dependencies

Direct dependencies are minimal:

- The C preprocessor must accept large `#define` macro sets.
- Consumers must include matching VCN 4.0.0 register address definitions, typically generated headers adjacent to this file.
- Consumers usually depend on AMDGPU register helpers/macros that combine these `_MASK` and `__SHIFT` constants into values or extract fields from register reads.

There are no local includes, no function calls, and no type dependencies in this chunk. The dependency is semantic rather than syntactic: macro names must match the register names used by driver code and the companion offset/header files.

## Risks And Edge Cases

- Boundary split risk: line 2277 starts after the beginning of `SCM_SUVD_CGC_CTRL`; line 4742 stops before the end of `UVD_LMI_SPH`. A merged report must join these with adjacent chunks to avoid treating partial blocks as complete.
- Generated-header drift: these constants are likely generated from hardware register descriptions. Manual edits or generator/version mismatch could silently corrupt register programming.
- Bit-width sensitivity: masks use `L`-suffixed constants and include high-bit masks such as `0x80000000L`, `0xF8000000L`, and full-width `0xFFFFFFFFL`. Consumer arithmetic must avoid signedness assumptions when using these in 32-bit register operations.
- Repetition risk: several CGC control blocks have nearly identical field layouts. Copy/paste or generator mistakes can be hard to spot because names differ while shifts and masks repeat.
- Low/high BAR pairing risk: many 64-bit BAR registers are represented as separate `_LOW` and `_HIGH` register fields. Consumers must program matching pairs consistently and in the correct hardware-required order.
- W1C/status ambiguity: interrupt/status/ack and semaphore timeout fields expose bit layout only. The macros do not encode whether a field is write-one-to-clear, read-only, sticky, or requires special sequencing.
- Hardware generation specificity: using these masks with a different VCN generation could compile cleanly but program wrong bits.

## Unresolved Cross-Chunk References

- `SCM_SUVD_CGC_CTRL` starts before this chunk. Its earliest shift definitions and comment header are in the previous chunk.
- `SAOE_SUVD_CGC_CTRL` immediately precedes this chunk and shares the same SUVD CGC-control field pattern, useful for comparing repeated clock-gating layouts.
- `UVD_LMI_SPH` continues after line 4742. This chunk only includes `ADDR`, `STS`, and `STS_VALID` shift definitions before the boundary; the rest of its masks and later LMI control registers are in the next chunk.
- Register offsets, reset values, access attributes, and enum meanings are not present in this `_sh_mask.h` chunk. They must be resolved from companion generated VCN 4.0.0 headers and/or hardware documentation.
- Consumer-side sequencing for firmware boot, ring setup, interrupt service, semaphore handling, and LMI programming is outside this header and must be researched in AMDGPU VCN implementation sources.


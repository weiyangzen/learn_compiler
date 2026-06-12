# Chunk Research: chunk_56a908803e82_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h`
Line range: 2567-5086

## Scope

This chunk is a generated-style AMD VCN 3.0.0 register shift/mask header slice. It exposes C preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used by driver code that reads or writes VCN/UVD hardware registers. There are no functions, types, data objects, branches, or runtime control flow in this chunk; the behavioral surface is the set of macro names and their literal bit encodings.

The chunk contains 2,142 `#define` lines and spans multiple register address blocks. It starts inside the existing `UVD_SOFT_RESET` register definition, continues through clock/reset, interrupt, ring buffer, VCPU, MPC, RBC, LMI, context-indirect, scratch, and memcheck fields, and ends inside the `UVD_MEMCHECK_SYS_INT_STAT` definition.

## API Surface

The exported API consists entirely of register field macros. Each register block follows a predictable pattern:

- `REGISTER__FIELD__SHIFT` names the least-significant bit index of a field.
- `REGISTER__FIELD_MASK` names the field mask to apply to the raw 32-bit register value.
- Single-field data registers often use a `DATA`, `BASE`, `BITS_31_0`, `BITS_63_32`, `RB_*`, or similar full-width field with `0xFFFFFFFFL`.
- Split 64-bit address registers appear as separate `_LOW` and `_HIGH` register macros, where low halves use `BITS_31_0` and high halves use `BITS_63_32`.

Major visible API groups:

- Reset and clock gating: trailing `UVD_SOFT_RESET` status masks, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_CGC_GATE`, `UVD_CGC_STATUS`, `UVD_CGC_CTRL`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_GATE`, `UVD_SUVD_CGC_STATUS`, `UVD_SUVD_CGC_CTRL`, plus second status/gate sets near lines 3662-3729.
- General-purpose command and message registers: `UVD_GPCOM_VCPU_*`, `UVD_GPCOM_SYS_*`, `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`, and `UVD_VCPU_INT_ROUTE`.
- Interrupt enable/status/ack families: `UVD_VCPU_INT_EN/STATUS/ACK`, `UVD_SUVD_INT_EN/STATUS/ACK`, `UVD_ENC_VCPU_INT_EN/STATUS/ACK`, `UVD_MASTINT_EN`, `UVD_SYS_INT_EN/STATUS/ACK`, `UVD_VCPU_INT_*2`, `UVD_SUVD_INT_*2`, and memcheck interrupt groups at the end.
- Ring-buffer and context registers: `UVD_RB_BASE_LO/HI`, `UVD_RB_SIZE`, `UVD_RB_RPTR`, `UVD_RB_WPTR`, replicated for RB2-RB4, output RB, audio RB, `UVD_RB_ARB_CTRL`, `UVD_CTX_INDEX`, and `UVD_CTX_DATA`.
- Decode/control compatibility registers: `UVD_CBUF_ID`, `UVD_CONTEXT_ID`, `UVD_CONTEXT_ID2`, `UVD_TOP_CTRL`, MPEG2/MPRD/DXVA-related macros, and 24 `UVD_GP_SCRATCH*` registers.
- `uvd0_ecpudec` block: VCPU cache/non-cache offsets and sizes, VCPU control flags, trace registers, PRID, and indirect index/data access.
- `uvd0_uvd_mpcdec` block: MPC swap, luma/chroma search/hit state, mux/ALU configuration, pitch, perf counters, and MPC indirect index/data.
- `uvd0_uvd_rbcdec` block: RBC indirect buffer/ring buffer control, VCPU access, firmware semaphore control, urgent request controls, write-pointer polling, sema command/address/timeouts, job start, buffer status, and swap control.
- `uvd0_lmi_adpdec` block: many LMI 64-bit BAR low/high pairs for RE, IT, MP, CM, DB, DBW, IDCT, MPRD, MPC, RBC, LBSI, VCPU cache/non-cache, CENC, SRE, MIF surfaces, BSP/BSD planes, MMSCH non-cache windows, image-paste/privacy surfaces, reference luma, plus LMI control/status/perf/credit/prefetch/VMID/swap/urgent/latency macros.
- `uvdctxind` block: context-indirect clock-gating memory controls (`UVD_CGC_MEM_CTRL`, `UVD_CGC_CTRL2`, `UVD_CGC_MEM_DS_CTRL`, `UVD_CGC_MEM_SD_CTRL`), software scratch registers `UVD_SW_SCRATCH_00` through `UVD_SW_SCRATCH_15`, and `UVD_MEMCHECK_SYS_INT_EN` plus the beginning of `UVD_MEMCHECK_SYS_INT_STAT`.

## Control Flow

There is no executable control flow in this chunk. Driver control flow is external: C code will combine these masks, shift values into fields, poll status bits, and acknowledge interrupts by writing the corresponding ack masks. The header itself only supplies constant encodings.

The implied hardware workflows visible from naming are:

- Soft reset and reset-status observation for UVD, SUVD, UDEC, VCPU, MMSCH, LMI, MPRD, MPC, IDCT, MIF, LCM, RE, and SRE units.
- Clock-gating enable/status/configuration paths for core UVD blocks, SUVD codec sub-blocks, and memory light/deep/shutdown controls.
- Interrupt lifecycle paths with parallel enable, status, and ack registers for VCPU, SYS, SUVD, encoder-VCPU, and memcheck sources.
- Ring-buffer setup and producer/consumer pointer management for up to four command rings, output rings, and audio rings.
- RBC semaphore and job-start coordination through command, address, timeout, status, and control fields.
- LMI memory aperture programming with many low/high 64-bit BAR fields and VMID/coherency/swap/urgent controls.

## State Model

The chunk does not allocate state, but the macros map to stateful hardware registers:

- Reset state: mask constants distinguish reset request bits from reset status bits. The leading lines are only the tail of `UVD_SOFT_RESET` status masks.
- Clock/power state: CGC gate/status/control and memory LS/DS/SD fields represent clock gating and memory power state per hardware sub-block.
- Interrupt state: enable, pending status, route, and acknowledge macros define the bit-level contract for interrupt delivery and clearing.
- Queue state: ring base, size, read pointer, write pointer, arbiter, poll, and status fields describe command-buffer state shared by firmware, host driver, and hardware.
- Addressing state: LMI BAR low/high, VMID, coherency, swap, credit, urgent, latency, and prefetch fields describe how hardware units access GPU memory.
- Debug/scratch state: general-purpose scratch, software scratch, trace, perfmon, latency counters, version, and status fields expose diagnostic or firmware-driver mailbox state.

## Dependencies

This header depends on the companion VCN register offset header for actual register addresses, typically `vcn_3_0_0_offset.h`. This file only defines bit layout; call sites need the matching offset macro to target a register and these shift/mask macros to encode or decode fields.

Consumers are AMDGPU VCN/UVD driver code and generated register access helpers. They commonly use these macros with register read/write wrappers and bitfield helper idioms. The macro names are global preprocessor symbols guarded only by `_vcn_3_0_0_SH_MASK_HEADER`, so they must remain consistent with sibling ASIC generations and the matching offset header.

This chunk also depends on cross-register naming consistency:

- `*_INT_EN`, `*_INT_STATUS`, and `*_INT_ACK` groups rely on matching bit positions across enable/status/ack registers.
- `*_LOW` and `*_HIGH` BAR pairs rely on adjacent low/high programming by external code to form 64-bit addresses.
- `UVD_CGC_*`, `UVD_SUVD_CGC_*`, and `UVD_CGC_MEM_*` groups rely on matching hardware sub-block names across gate, status, and control registers.

## Risks

- The chunk boundaries split register definitions. Treating this chunk in isolation can make `UVD_SOFT_RESET` and `UVD_MEMCHECK_SYS_INT_STAT` look incomplete.
- Because this is a macro-only generated header, any typo or bit-position mismatch is compile-time invisible unless a consumer references the specific name or runtime hardware behavior fails.
- Duplicate-ish field naming across register families (`*_EN`, `*_INT`, `*_ACK`, `*_MASK`) increases the risk of using an enable mask where an ack/status mask was intended.
- Many fields cover privileged hardware controls such as resets, VMIDs, BARs, coherency, urgent/stall controls, and ring-buffer arbitration. Incorrect use can hang VCN, break firmware communication, corrupt command processing, or program the wrong memory aperture.
- Some names encode hardware generations or legacy UVD terminology inside a VCN 3.0.0 header. Consumers must include the correct ASIC-specific header, not rely on a same-named macro from another generation.
- The LMI section has many similar 64-bit BAR low/high pairs. Swapping `_LOW`/`_HIGH`, using the wrong surface pair, or missing a VMID/coherency companion setting is a likely integration error outside this file.

## Unresolved Cross-Chunk References

- Lines 2567-2578 are the trailing masks for `UVD_SOFT_RESET`. The corresponding `//UVD_SOFT_RESET` marker and all `__SHIFT` definitions begin before line 2567, so a complete report of that register needs the previous chunk.
- `UVD_MEMCHECK_SYS_INT_STAT` begins at line 5036 but is incomplete at line 5086. Remaining masks, and likely the following `UVD_MEMCHECK_SYS_INT_ACK` register, continue after this chunk and need the next chunk.
- The report cannot validate whether every field matches its address macro because register offsets are in the companion offset header and outside this requested line range.
- Runtime meaning for firmware mailbox values, GPCOM command payloads, ring-buffer protocols, semaphore command encodings, and scratch-register conventions is not defined in this mask header; it must be resolved from AMDGPU VCN driver code and firmware interface documentation.

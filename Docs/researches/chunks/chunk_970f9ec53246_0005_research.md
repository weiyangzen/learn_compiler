# Chunk Research: chunk_970f9ec53246_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`
Line range: 9719-10919

## Scope

This chunk is the tail portion of a generated AMD VCN 4.0.3 register shift/mask header. It contains C preprocessor constants only: no functions, structs, inline helpers, executable statements, or runtime branches.

The range starts at `UVD_JMI5_UVD_LMI_JRBC_CTRL` and therefore excludes the immediately preceding `UVD_JMI5_UVD_JPEG_DEC_PF_CTRL` field macros for the same `aid_uvd0_uvd_jmi5_uvd_jmi_dec` address block. It then covers complete JMI6 and JMI7 decoder-side register-mask blocks, the `uvdctxind` context-indexed controls, the `lmi_adp_indirect` CRC/swap/memcheck blocks, and the file-closing `#endif`.

Within the requested lines there are 1,064 `#define` macros: 532 `__SHIFT` definitions and 532 `_MASK` definitions. The shift/mask count is balanced for this chunk even though the JMI5 address block is not complete at the start of the range.

## APIs And Register Families

The exported API is a macro namespace for packing and testing VCN register fields. Each visible field is represented by two symbols:

- `<REGISTER>__<FIELD>__SHIFT` for the field's low bit.
- `<REGISTER>__<FIELD>_MASK` for the field's mask.

Major visible families:

- `UVD_JMI5_*`, `UVD_JMI6_*`, and `UVD_JMI7_*` JPEG/JRBC/LMI/JMI decoder-instance fields. These define LMI read/write arbitration enables, maximum burst fields, swap fields, JPEG/JRBC drop controls, VMID selectors, 64-bit BAR low/high halves, preempt fence/BAR/VMID fields, decoder memory-swap controls, atomic write controls, and atomic/JPEG/JRBC memory base selectors. JMI6 and JMI7 include their `UVD_JPEG_DEC_PF_CTRL` page-fault handling and software-gating fields; JMI5's matching PF control block is just before this range.
- `UVD_CGC_*` context-indexed clock/memory gating controls. `UVD_CGC_MEM_CTRL` exposes light-sleep enables for LMI, MPC, MPRD, WCB, UDEC subblocks, SYS, VCPU, MIF, LCM, MMSCH, and MPC1 plus set/clear delay fields. `UVD_CGC_CTRL2` exposes dynamic clock ramp enables and a gater divider field. `UVD_CGC_MEM_DS_CTRL` and `UVD_CGC_MEM_SD_CTRL` expose deep-sleep and shutdown enables for the same memory/subblock families.
- `UVD_SW_SCRATCH_00` through `UVD_SW_SCRATCH_15`, each a full 32-bit `DATA` field.
- `UVD_IH_SEM_CTRL`, which describes interrupt-handler/semaphore stall enables, clean-status bits, VMID, user-data, and ring-id fields.
- `UVD_LMI_CRC0`, `UVD_LMI_CRC1`, `UVD_LMI_CRC2`, `UVD_LMI_CRC3`, and `UVD_LMI_CRC10` through `UVD_LMI_CRC15`, each exposing a full 32-bit `DATA` field.
- `UVD_LMI_SWAP_CNTL2`, defining SCPU read/write, atomic, CENC, and FBC key memory-controller swap fields.
- `UVD_MEMCHECK_*` interrupt enable/status/ack layouts for system and VCPU reporting. The first-generation memcheck registers cover broad low/high error or ack classes such as RE, IT, MP, DB, DBW, CM, MIF reference/DBW/CM co-location, VCPU, BSP0/BSP1, SRE, IT read, CM read, DB read, MIF read, IDCT, MPC, LBSI, RBC, BSP2/BSP3, SCLR/SCLR2, and PREF.
- `UVD_MEMCHECK2_*` system and VCPU status/ack layouts. These focus on read-side low/high error or ack bits for CM, DB, MIF, IDCT, MPC, LBSI, RBC, BSP2/BSP3, SCLR/SCLR2, and PREF.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. Comment lines identify register names or address-block transitions.
2. `__SHIFT` macros list field positions for each register.
3. `_MASK` macros list the corresponding bit masks.
4. Repeated hardware instances are represented by repeated generated macro families for JMI5, JMI6, and JMI7 rather than by C loops or templates.

The ordering still matters for research and merge validation. JMI5 is a continuation from a previous chunk; JMI6 and JMI7 are full repeated blocks; `uvdctxind` and `lmi_adp_indirect` are separate address-block contexts; the final `#endif` closes the header guard started outside this range.

## State

This header owns no mutable runtime state. It contributes compile-time symbolic state to translation units that include the VCN 4.0.3 generated register headers.

Important encoded state includes:

- LMI/JMI memory-transaction behavior for JPEG and JRBC clients: arbitration wait bits, read/write maximum burst sizes, byte/word swap modes, and read/write/atomic drop controls.
- Per-client VMID selectors for JRBC indirect buffers, JRBC ring buffers, JPEG reads/writes, JPEG preempt, and JPEG atomic writes.
- Split 64-bit base-address fields for JPEG preempt fences, JPEG read/write windows, JRBC ring/indirect-buffer windows, memory-write windows, and atomic write windows. Each low/high register exposes a full-width 32-bit half.
- Decoder-side swap policy for ring buffers, indirect buffers, memory read/write paths, preempt writes, JPEG reads/writes, and atomic paths.
- Context-indexed memory power controls for light sleep, deep sleep, shutdown, dynamic clock ramping, and memory-gating delays.
- Scratch and CRC data slots as full 32-bit fields.
- Interrupt/semaphore control state for IH stall behavior, semaphore stall behavior, clean status, VMID, user data, and ring id.
- Memcheck interrupt enable, status, and acknowledgement bit layouts for both system and VCPU destinations, including separate low/high error reporting for many UVD subblocks.

Because these are global preprocessor names, a wrong mask or shift silently changes every call site that packs, clears, or tests the affected VCN register field.

## Dependencies

This chunk depends on context outside the requested lines:

- The include guard, generated-file provenance, top-level register namespace, and earlier VCN mask families are outside this chunk.
- The start of `aid_uvd0_uvd_jmi5_uvd_jmi_dec`, including `UVD_JMI5_UVD_JPEG_DEC_PF_CTRL`, is immediately before line 9719.
- Numeric register offsets are not in this `_sh_mask.h` header. Consumers need the companion VCN 4.0.3 offset headers and AMDGPU register access helpers to combine offsets with these field masks.
- Hardware behavior such as reset values, access types, write-one-to-clear semantics, privilege constraints, clock/power sequencing, and side effects is not encoded here.
- JMI5/JMI6/JMI7 macro repetition assumes external driver logic knows which physical decoder/JMI instance is being programmed and whether the ASIC exposes that instance.
- Memcheck status/ack users need external interrupt and recovery code to interpret whether low/high bits represent address-bound violations, memory protection, or other hardware-documented fault classes.

## Risks And Edge Cases

- The range starts inside the JMI5 address block. JMI5's `UVD_JPEG_DEC_PF_CTRL` shift/mask macros are absent here, while JMI6 and JMI7 include their PF control fields. A merged report should connect this chunk with the previous one before comparing JMI instance coverage.
- JMI5, JMI6, and JMI7 definitions are highly repetitive but instance-prefixed. Manual normalization or copy/paste edits would risk changing the instance number while preserving plausible-looking field names.
- Some same-purpose register families use different bit positions between system and VCPU views. For example, memcheck2 system status places `MIF_BSP2` fields at bits 22-23, while memcheck2 VCPU status places them at bits 18-19. Consumers should not assume identical layouts from similar field names.
- The first-generation memcheck status and ack registers report only some read-side categories in the high bits visible here; enable registers use a different one-bit-per-category layout. Enable masks cannot be reused directly as status or ack masks.
- Full-width `0xFFFFFFFFL` data and BAR-half masks are intentionally broad. Callers still need offset, alignment, and high/low write-order rules from hardware documentation or existing driver sequencing.
- Power-gating and memory-sleep fields affect VCN availability. Incorrect masks in `UVD_CGC_MEM_CTRL`, `UVD_CGC_MEM_DS_CTRL`, or `UVD_CGC_MEM_SD_CTRL` could gate a required subblock or leave one powered unexpectedly.
- Drop controls and atomic controls can suppress or alter memory transactions. Misprogramming `JPEG_LMI_DROP` or `UVD_JMI_ATOMIC_CNTL` fields could hide faults or break JPEG/JRBC memory traffic.
- The chunk ends with the header's closing `#endif`; there is no next in-file register block after line 10919, but the matching `#ifndef/#define` guard is outside this chunk.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `aid_uvd0_uvd_jmi5_uvd_jmi_dec`, especially `UVD_JMI5_UVD_JPEG_DEC_PF_CTRL`.
- Previous chunks: include guard start, generated-header metadata, earlier VCN/JMI instances, and any register-mask families that conceptually pair with the JMI5-7 blocks.
- Companion generated headers: VCN 4.0.3 register offsets/base indices and any enum/value headers used to provide legal field values for these masks.
- Driver call sites: AMDGPU VCN initialization, ring setup, power-gating, interrupt handling, and memory-check recovery code that actually reads or writes these registers is outside this source chunk.
- Hardware specification: reset values, access permissions, write-clear behavior, sequencing requirements, and ASIC-instance availability cannot be resolved from this mask-only chunk.

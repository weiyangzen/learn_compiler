# Chunk Research: chunk_56cd3a1e741c_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h`
Line range: 7309-8614

## Scope

This chunk is the final slice of the generated AMD VCN 4.0.5 register shift/mask header. It contains only preprocessor constants and address-block comments; there are no C functions, structs, enums, includes, or executable statements in this range.

The range starts at `VCN_MES_LOCAL_SCRATCH_BASE_LO` and ends with the file's closing `#endif`. It includes 1,021 `#define` lines and covers several VCN/UVD address blocks: a preceding VCN MES register tail, `uvd_vcn_hypdec`, `uvd_slmi_adpdec`, `uvdctxind`, `uvd_pg_indirect`, `ecpu_indirect`, and `lmi_adp_indirect`.

## APIs And Macro Surface

The exported API is the standard generated AMD register-field convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Callers use these macros with companion register-offset headers and AMDGPU MMIO helpers to encode, clear, read, and test fields in 32-bit VCN/UVD hardware registers. The field definitions in this chunk cover:

- VCN MES scratch, performance counter, pending interrupt, program-counter high bits, interrupt data payloads 16-31, and DC aperture base/mask/control registers for apertures 0-15.
- `uvd_vcn_hypdec` instruction/data cache base, memory instruction/data base and bound registers, and VMID/cache-policy/execute-disable control fields.
- `uvd_slmi_adpdec` MMSCH non-cacheable 64-bit BARs for NC0-NC7, per-NC VMIDs, MMSCH LMI control, MMSCH LMI status, active PF/VF selection, and UMSCH LMI clean status.
- `uvdctxind` clock-gating memory light-sleep/deep-sleep/shut-down controls, dynamic clock ramp control, software scratch registers 00-15, interrupt-handler/semaphore control, and row-preemption feature control.
- `uvd_pg_indirect` general performance counter target/status/control fields.
- `ecpu_indirect` VCPU cache-miss counter, cache-miss address/count/control, and VCPU external 40-bit addressing mode fields.
- `lmi_adp_indirect` LMI CRC registers, UVD read/write byte-swap controls, internal VMID packing registers, cache/arbiter/burst/write-combine/isoc controls, clean/drop status, 40-bit and 64-bit BAR slices, memory-interface swap/coherency controls, memory-controller latency monitor/config registers, and memcheck interrupt status/acknowledge fields.

## Control Flow

There is no direct software control flow in this header chunk. Its macros influence hardware control flow indirectly when driver code builds register values for initialization, context setup, diagnostics, power management, interrupt handling, and memory-client routing.

Important sequencing implied by the visible fields includes:

- MES apertures are programmed as base/mask/control triples. The control register carries VMID and bypass-mode bits, so address windows must be paired with the intended translation/bypass state.
- Hypdec instruction/data cache and memory base/bound fields split addresses across low/high registers, requiring ordered multi-register programming by consumers.
- MMSCH/UMSCH LMI control and status fields expose read/write enables, drop controls, clean bits, coherency, swap policy, VMID ownership, and unsupported AXI access interrupts; callers must poll or acknowledge status according to hardware sequencing outside this chunk.
- Clock-gating memory controls expose per-block light sleep, deep sleep, and shut-down enable bits, plus set/clear delays. These fields are usually updated as part of power-gating or clock-gating transitions rather than arbitrary writes.
- Performance counter controls provide clear/start/countup bits and target/status low/high registers; software must clear, configure, start, read, and stop in a stable sequence.
- Memcheck status and ack registers mirror error channels. Software reads `*_INT_STAT` bits and writes corresponding `*_INT_ACK` bits to clear or acknowledge errors.

## State Modeled By The Macros

The chunk models hardware register state, not software-owned state.

Major state categories:

- Addressing and memory windows: local scratch base high/low halves, MES DC aperture base/mask/control fields, hypdec instruction/data base and bound registers, MMSCH NC BARs, VCPU NC BARs, MIF BSP/BSD/ref/GPGPU/current/chroma/DBW BARs, atomic-user write BARs, prefetch BARs, and 40-bit/64-bit extension-mode fields.
- VMID assignment: packed four-bit VMID fields for MES apertures, MMSCH NC0-NC7, UVD LMI internal clients, MIF clients, BSP/BSD channels, privacy/image-paste channels, VCPU NC windows, and MIF general read/write clients.
- Cache and memory behavior: instruction/data cache enables and flushes, VCPU cache-miss collection and counters, read/write burst sizing, write-combine timers and maxima, read-combine state, cache coherency disable/clean-select bits, swap/endian policy, privileged/transaction/urgent flags, and drop controls.
- Power and clock gating: `UVD_CGC_MEM_CTRL`, `UVD_CGC_MEM_DS_CTRL`, `UVD_CGC_MEM_SD_CTRL`, and `UVD_CGC_CTRL2` fields for per-subblock memory low-power modes and dynamic clock ramping.
- Diagnostics and counters: software scratch registers, LMI CRC registers, general performance counters, memory-controller latency histogram/config registers, and cache-miss counters/address captures.
- Interrupt/error state: MES pending interrupt and interrupt data registers, MMSCH LMI unsupported access status, IH/semaphore clean/stall controls, and memcheck system/VCPU interrupt status and acknowledgement bits for low/high boundary violations on clients such as CM, DB, MIF, IDCT, MPC, LBSI, RBC, BSP, SCLR, PREF, and related clients.

## Dependencies

This chunk is useful only with surrounding generated AMD ASIC headers and driver code:

- Register address/offset macros are not defined here; they live in companion VCN 4.0.5 offset headers.
- Hardware access helpers and register-composition utilities are outside this header, typically in AMDGPU/DRM driver code.
- The source file's header guard and the earlier VCN register families are outside or before this chunk; this slice only closes the guard at line 8614.
- Legal enum values and hardware reset defaults are not provided. For fields such as cache policy, swap modes, VMID selection, transaction type, latency monitor input selection, bypass mode, and performance-counter event selection, callers need hardware documentation or higher-level driver conventions.
- Sibling ASIC headers may define similar register names with different masks or field availability. Consumers must include the VCN 4.0.5 version matching the active ASIC generation.

## Risks And Invariants

- Manual edits are high risk. A wrong mask or shift can silently program the wrong MMIO bits, breaking address translation, cache control, power gating, interrupt acknowledgement, or memory-client isolation.
- Many fields encode split addresses or packed four-bit VMIDs. Callers must mask/range-check values before shifting; this header does not validate field width.
- Several visible registers expose only `__SHIFT` macros in this chunk, without matching `_MASK` macros nearby. Examples include `UVD_GPCNT*` target/status registers, many `ecpu_indirect` cache-miss fields, some `lmi_adp_indirect` BAR and control fields, and latency monitor fields. This appears generated, but consumers expecting every shift to have a mask must handle absent masks.
- High-bit masks such as `0x80000000L` appear in interrupt and PF/VF fields. Register values should be treated as unsigned 32-bit values to avoid signedness-sensitive arithmetic.
- Memcheck status and ack families are similar but not identical: system interrupt BSP2/BSP3/SCLR/PREF bits occupy high positions starting at bit 22, while VCPU interrupt variants use lower positions starting at bit 18. Copying one family's masks into the other would acknowledge or report the wrong error source.
- Repeated indexed register groups must stay aligned: MES DC aperture 0-15 triples, MMSCH NC0-NC7 BARs and VMIDs, software scratch 00-15, LMI CRC0-15, VCPU NC2-NC7 BARs, atomic user0-user3 BARs, and memcheck status/ack pairs.
- Fields named with `MASK` as a semantic word would generate `*_MASK_MASK` style names in other parts of the file; this chunk mainly uses ordinary `_MASK` suffixes, but downstream tooling should preserve generated names rather than normalizing them.

## Unresolved Cross-Chunk References

- Lines before 7309 contain the beginning of this header, the guard, and earlier VCN/UVD register families needed for a complete per-file report.
- The chunk starts in the later part of the VCN MES section; preceding MES base, control, interrupt, and scratch definitions are outside this range.
- Register offsets, block-instance address maps, and hardware programming sequences are not visible in this mask header.
- Higher-level AMDGPU VCN code that consumes these macros for firmware setup, ring/MES initialization, VMID assignment, cache control, power management, performance counters, and interrupt handling is outside this chunk.
- Hardware documentation is needed to resolve legal values, side effects, reset defaults, write-one-to-clear behavior, and ordering constraints for the registers represented here.

# Chunk Research: chunk_9b557fe0f516_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 22330-24784

## Scope

This chunk is a middle slice of the generated AMD GC 9.1 register shift/mask header. It contains 2,154 preprocessor `#define` constants: 1,076 `__SHIFT` macros and 1,078 `_MASK` macros. There are no C functions, structs, enums, branches, or executable statements in this range.

The range starts inside `CPG_PERFCOUNTER0_SELECT1`; the `CNTR_SEL2` and `CNTR_SEL3` shift definitions for that register are before line 22330, while their masks are visible here. The range ends after `RLC_SRM_INDEX_CNTL_ADDR_2`; later `RLC_SRM_INDEX_CNTL_ADDR_*` and data registers continue after this chunk.

## APIs And Data Defined

- The public interface is generated preprocessor constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `__SHIFT` constants give the least-significant bit position for a hardware register field; `_MASK` constants give the positioned bit mask for that field.
- These macros are field metadata only. Register addresses live in the matching GC 9.1 offset header, not in this file.
- Lines 22330-23870 cover the rest of the `gc_perfsdec` area: CP/CPF/CPC/CPG perf-counter selectors, CP perfmon control, TC perf-counter windows, latency-stat selectors, draw-window/object controls, GRBM perf-counter selectors, graphics pipeline perf-counter selectors for WD, IA, VGT, PA, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, plus RLC SPM perfmon controls and RMI perf counters.
- Lines 23871-23908 define `gc_utcl2_atcl2pfcntldec` ATC L2 performance counter configuration and result-control fields.
- Lines 23909-24012 define `gc_utcl2_vml2pldec` MC VM L2 performance counter configuration for counters 0-7 and result-control fields.
- Lines 24013-24784 define the beginning and middle of `gc_rlcpdec`: RLC control/status, safe-mode handshakes, memory sleep controls, timers, SERDES masks/busy/read/write controls, interrupts, load-balancing and power-gating controls, clock-count registers, GPM thread controls/status/scratch/general registers, SPM memory-controller and interrupt controls, SMU messaging, and SRM command/address/data controls.

## Control Flow

There is no runtime control flow in this chunk. The effective control path is external:

1. AMDGPU code includes the generated GC 9.1 register headers.
2. Call sites pair register-address macros with the shift/mask macros in this file.
3. MMIO helper code composes register values, extracts fields, or tests status bits by applying these constants.
4. Hardware behavior changes only when consuming code writes the corresponding registers.

The repeated perf-counter selector shapes imply a common external programming sequence: select events and counter modes, enable sampling or windows, read counter result registers from adjacent generated-header chunks, and clear or reset counters as needed.

## State And Data Effects

- The header itself has no mutable software state and performs no hardware access.
- The represented state is GPU hardware register state for performance monitoring, command processor drawing controls, graphics-block busy masks, RLC firmware control, RLC power management, and RLC memory/register access windows.
- Perf-counter selector fields typically encode event selectors, secondary selectors, counter modes, SPM mode, window selection, enable bits, and clear bits.
- GRBM selector fields expose user-defined busy/clean masks for major blocks such as DB, CB, VGT, TA, SX, SPI, SC, PA, CP, IA, GDS, RLC, TC, WD, UTCL2, EA, and RMI.
- RLC fields model control and observation state: enable/step/retry, busy status, safe-mode command/message/response, memory light/deep sleep timing, timer enables/status, interrupt pending IDs, load-balancing counters and CU masks, CGCG/CGLS and MGCG override controls, dynamic/static CU power-gating masks, SERDES master masks and busy bits, GPM thread state, scratch/general registers, SPM interrupt state, SMU command messaging, and SRM transfer commands.
- Several fields are full-width `0xFFFFFFFFL` data or mask fields. These are intentional for counters, timestamps, CU masks, GPM scratch/general data, SERDES data, and command payload registers.

## Dependencies

- This chunk depends on the outer include guard and generated-file context from the top of `gc_9_1_sh_mask.h`, outside the requested range.
- It is normally paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`, which supplies register offsets for the same register names.
- Repository search shows `gc/gc_9_1_offset.h` included from `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c`; this chunk supplies field metadata that would be used with the same GC 9.1 register naming contract.
- Runtime dependencies are AMDGPU register access helpers and any code that uses token-pasted `__SHIFT`/`_MASK` names to build packed MMIO values.
- Semantic dependencies such as legal event selector values, write-one-to-clear behavior, reset values, and sequencing rules are not encoded in this header; they come from ASIC register documentation or higher-level driver code.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong shift or mask can compile successfully while programming or reading the wrong hardware field.
- The chunk boundary splits `CPG_PERFCOUNTER0_SELECT1`, so chunk-local validation should not report that register as missing masks or shifts without checking the previous chunk.
- Repeated perf-counter blocks are vulnerable to generation or copy/paste drift. Many blocks share layouts but differ in field width, for example CPF/CPC use smaller index masks than CPG in TC window and latency-stat selectors.
- Fields named `RESERVED`, `SPARE`, clock-gating, power-gating, reset, safe-mode, or SERDES command fields should not be written casually by consumers. The macros do not encode access permissions or hardware sequencing requirements.
- `0x80000000L` and other high-bit masks use an `L` suffix. Existing kernel register helpers should preserve the intended 32-bit register semantics and avoid signedness-sensitive local rewrites.
- Status, enable, clear, force, busy, and command fields all use the same macro style. Correct behavior depends on call sites knowing whether a field is read-only, write-one-to-clear, sticky, or command-triggering.
- Full-width masks are common and should not be treated as suspicious by automated checks unless cross-checked against the generated offset/header source.

## Unresolved Cross-Chunk References

- Lines before 22330 contain the beginning of `CPG_PERFCOUNTER0_SELECT1`, including `CNTR_SEL2` and `CNTR_SEL3` shift definitions, plus earlier GC performance/result-counter definitions.
- Lines after 24784 continue the `RLC_SRM_INDEX_CNTL_ADDR_*` series and likely define matching `RLC_SRM_INDEX_CNTL_DATA_*` registers and later RLC/SRM fields.
- The matching offset definitions are outside this chunk in `gc_9_1_offset.h`; this report cannot verify that every visible field macro has a corresponding register address macro.
- Counter event selector meanings, RLC safe-mode command encodings, SRM operation encodings, and SERDES master IDs are not explained in this generated mask slice.
- Driver call sites that determine runtime sequencing and side effects are outside the requested range.

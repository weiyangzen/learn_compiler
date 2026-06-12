# Chunk Research: chunk_594088a15a06_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`
Line range: 2455-4838

## Scope

This chunk is a generated AMDGPU MMHUB 2.0.0 register shift/mask header segment. It contains only preprocessor `#define` constants and comment delimiters; it defines no C functions, structs, enums, storage, or executable control flow. The macros are the local API surface used by register access code to compose, extract, and document bitfields for MMHUB memory arbitration, address decode, power control, performance counters, L1 TLB status, and the start of ATC L2 control.

The range starts in the middle of `MMEA0_DRAM_WR_LAZY` and ends in the middle of `MM_ATC_L2_CNTL2`, so both boundary registers require adjacent chunks for complete per-register coverage.

## API Surface

The public API in this chunk is a set of shift and mask macros named in the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Each pair identifies a field's bit offset and masked bit range in a 32-bit hardware register value. Mask constants use an `L` suffix and are intended for C preprocessor use with AMD register helper macros and read-modify-write paths elsewhere in the DRM AMDGPU driver.

Major register families covered:

- `MMEA0_DRAM_*`: DRAM request accumulation, CAM depth/reorder controls, page burst limits, and read/write priority policies based on age, queuing, fixed priority, urgency, and quantum thresholds.
- `MMEA0_ADDRNORM*`, `MMEA0_ADDRDEC*`, and `MMEA0_ADDRDECDRAM*`: address normalization, DRAM hole and NP2 channel configuration, bank/hash/channel-select controls, harvest address windows, base/mask/config/selection fields for chip-select groups, and redundant memory selection fields.
- `MMEA0_IO_*`: I/O read/write client-to-group mapping, combine flush controls, group burst limits, priority aging/queuing/fixed/urgency/quantum fields, and large urgency-masking matrices.
- `MMEA0_SDP_*`: SDP arbitration, DRAM and I/O priority, credits, tag and virtual-channel reserve pools, virtual-channel data reserve pools, and request control overrides.
- `MMEA0_MISC*`, `MMEA0_LATENCY_SAMPLING`, `MMEA0_CGTT_CLK_CTRL`: miscellaneous arbitration behavior, early write return controls, link manager timing, chip-select switching behavior, latency sampler selectors, and clock/power gating timing and overrides.
- `MMEA0_PERFCOUNTER*`, `MMEA0_EDC_*`, `MMEA0_ERR_STATUS`, `MMEA0_DSM_*`: performance counter low/high/config/result controls, EDC count/mode/status fields, error status bits, and diagnostic/error-injection controls for multiple command/data/page memories.
- `PCTL_*`: power-controller miscellaneous controls, deep-sleep masks/overrides, power-gating ignore and DAGB settings, RENG RAM index/data/execute controls for PCTL instances 0-2, state-controller save/exclusion ranges, per-instance misc controls, and PCTL performance counters.
- `MMMC_VM_MX_L1_*`: L1 TLB status bits for TLB0-TLB7 and L1 performance counter config/result/low/high fields.
- `MM_ATC_L2_CNTL`: ATC L2 translation request and cache invalidation controls.
- Start of `MM_ATC_L2_CNTL2`: the first four shift definitions for ATC L2 bank/cache update behavior.

## Control Flow

There is no runtime control flow in this chunk. The logical flow is declarative and register-ordered:

1. The chunk continues the `MMEA0_DRAM_WR_LAZY` register from the previous chunk.
2. It proceeds through the remainder of the `MMEA0` memory engine/arbitration/address-decode block.
3. It transitions at line 4298 into `addressBlock: mmhub_pctldec`, defining PCTL power/deep-sleep/register-engine/perf-counter bitfields.
4. It transitions at line 4706 into `addressBlock: mmhub_l1tlb_mmvml1pfdec`, defining repeated TLB status fields.
5. It transitions at line 4749 into `addressBlock: mmhub_l1tlb_mmvml1pldec`, defining L1 perf-counter configuration and result control.
6. It transitions at line 4809 into `addressBlock: mmhub_l1tlb_mmvml1prdec`, defining L1 perf-counter low/high result fields.
7. It transitions at line 4820 into `addressBlock: mmhub_mmutcl2_mmatcl2dec`, defining ATC L2 control fields until the chunk boundary cuts off `MM_ATC_L2_CNTL2`.

Consumers provide the executable behavior by including this header and applying these masks/shifts to MMIO register reads and writes.

## State Model

The file itself has no mutable software state. The macros describe mutable hardware register state in MMHUB blocks:

- Arbitration and priority state for DRAM, GMI, I/O, and SDP traffic.
- Address decode state for normalized address ranges, DRAM holes, NP2 channel mapping, chip-select base/mask/config, row/column selection, and harvest windows.
- Power-management state for deep sleep, power gating, register save ranges, RENG execution, and clock gating overrides.
- Observability state for performance counters, latency sampling, TLB busy/parity status, EDC counters, and error status.
- Diagnostic state for DSM irritator values, single-write controls, and error injection delays.

Because fields are represented independently as macros, correctness depends on external code pairing the right register address macro with the matching shift/mask macro from this header.

## Dependencies

Direct dependencies visible in this chunk are minimal:

- The header guard and copyright/license are outside this line range but govern the file as a whole.
- The macros depend on register address definitions from companion MMHUB headers, typically the corresponding `*_offset.h` file or related generated register headers.
- Consumers depend on AMDGPU register helper conventions such as shifting values into `*_MASK` ranges and extracting values by applying `*_MASK` then shifting by `*_SHIFT`.
- Similar macro names appear across other MMHUB generations, so version-specific users must include the matching `mmhub_2_0_0_sh_mask.h` rather than assuming compatible bit layouts across IP versions.

No local include directives or type dependencies are introduced within this chunk.

## Risks

- Boundary risk: line 2455 omits the first two shift definitions and the register comment for `MMEA0_DRAM_WR_LAZY`; line 4838 omits the remaining `MM_ATC_L2_CNTL2` shifts and all masks. A merged report must reconcile these partial registers with neighboring chunks.
- Silent hardware misprogramming risk: a wrong shift/mask value compiles cleanly but can write or read the wrong hardware bits.
- Cross-generation risk: many names are reused in other MMHUB headers while bit positions can differ, especially ATC L2 fields in later versions. Consumers must not mix masks from this file with offsets from another IP generation.
- Read-modify-write risk: fields sharing a register require callers to preserve unrelated bits with the correct mask discipline.
- Signedness/width risk: masks such as `0x80000000L`, `0xFFFFFFFFL`, and high-half masks rely on callers using suitable unsigned-width operations when composing 32-bit register values.
- Repetition risk: repeated register families for read/write, channel 0/1, chip-select groups, PCTL instances, and perf counters make copy/paste mistakes hard to detect by compiler diagnostics.

## Unresolved Cross-Chunk References

- Previous chunk: complete `MMEA0_DRAM_WR_LAZY` context starts before line 2455, including the `GROUP0_DELAY` and `GROUP1_DELAY` shifts and the register comment.
- Next chunk: complete `MM_ATC_L2_CNTL2` context continues after line 4838, including additional fields such as VMID/update wildcard behavior and the associated masks.
- Companion address definitions: this chunk defines bitfields only; the actual register offsets for all `MMEA0_*`, `PCTL_*`, `MMMC_VM_MX_L1_*`, and `MM_ATC_L2_*` registers must be resolved from the matching generated offset/header file.
- Semantic values for enumerated-looking fields such as priority modes, cache invalidate modes, perf counter select/mode values, and DSM injection modes are not defined in this chunk.

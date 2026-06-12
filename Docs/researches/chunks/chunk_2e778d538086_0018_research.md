# Chunk Research: chunk_2e778d538086_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 40287-42654

## Scope

This chunk is a generated AMDGPU MMHUB 9.4.1 register bitfield header slice. It contains C preprocessor constants for register field shifts and masks, not executable code. The visible definitions cover the tail of the `MMEA7` register group, the `mmhub_pctldec1` `PCTL1_*` block, L1 TLB status/performance counter blocks, the `ATCL2_1_*` ATC L2 block, and the beginning of `VML2PF1_VM_L2_CNTL`.

The chunk starts inside the `MMEA7_ADDRDEC2_RM_SEL_CS23` definition sequence: only the mask macros are visible here; the corresponding shift macros are in the previous chunk. It ends inside the `VML2PF1_VM_L2_CNTL` sequence: several masks are visible, but the remaining masks and subsequent `VML2PF1` registers continue in the next chunk.

## APIs And Exports

The exported interface is a large set of `#define` macros following the AMD register header convention:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a hardware register field.
- `REGISTER__FIELD_MASK` gives the pre-shifted mask for the same field.

There are no C functions, structs, enums, inline helpers, or include guards introduced in this slice. These macros are intended to be consumed by AMDGPU register programming code and helper macros that assemble or extract register fields.

Major macro groups visible in this range:

- `MMEA7_ADDRDEC2_RM_SEL_*`, `MMEA7_ADDRNORM*`, and `MMEA7_ADDRDEC_SELECT` describe address decode, channel/rank selection, and DRAM/GMI address normalization controls.
- `MMEA7_IO_*` defines read/write client-to-group mappings, combine flush timers, burst limits, priority aging/queuing/fixed/urgency coefficients, urgency masks for CIDs 0-31, and priority quanta.
- `MMEA7_SDP_*` defines DRAM/GMI/final arbitration, SDP priorities, credits, tag/VCC/VCD reserves, and request control fields.
- `MMEA7_MISC`, `MMEA7_MISC2`, `MMEA7_LATENCY_SAMPLING`, `MMEA7_PERFCOUNTER*`, `MMEA7_EDC_*`, `MMEA7_DSM_*`, `MMEA7_CGTT_CLK_CTRL`, and `MMEA7_ERR_STATUS` define miscellaneous behavior, performance collection, error detection/correction counters, DSM error-injection controls, clock gating controls, and error status bits.
- `PCTL1_*` defines power/deep-sleep and save/restore controls for MMHUB PCTL instance 1, including UTCL2 and slices 0-4.
- `VML1_1_*`, `VML1PL1_*`, and `VML1PR1_*` define L1 TLB status and L1 perf counter configuration/result registers.
- `ATCL2_1_*` defines ATC L2 translation request, cache control/data, status, clock gating, memory light-sleep, DSM injection, transaction limit, and group real-time class fields.
- `VML2PF1_VM_L2_CNTL` begins the VM L2 page-fault/cache control register definition.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order:

1. A continuation of `MMEA7` address decoder mask constants.
2. `MMEA7` IO priority, arbitration, perf, EDC, DSM, clock-gating, error, and address-decoder selection constants.
3. A new `// addressBlock: mmhub_pctldec1` section containing `PCTL1` power/deep-sleep and save/restore constants.
4. New L1 TLB and L1 perf counter address blocks for instance `:1`.
5. `ATCL2_1` ATC L2 control/status/cache constants.
6. The opening of the `VML2PF1` VM L2 control address block.

Consumers impose control flow externally by using these masks in register read/modify/write sequences, status polling, invalidation, power-gating, or error injection paths.

## State Represented

The state modeled by these macros is hardware register state in the MMHUB block:

- Address mapping state: rank-map selectors, column/channel selection, DRAM/GMI hash interleave controls, and selectable DRAM/GMI address decoder channel ranges.
- IO arbitration state: read/write client IDs mapped to four groups, group flush timers, group burst limits, aging/queuing/fixed/urgency coefficients, urgency mask bits for 32 client IDs, and priority quanta.
- SDP arbitration state: DRAM/GMI/final selection and priority values, credit counters, reserve thresholds, and request routing/control fields.
- Observability state: latency sampling selectors and counters, MMEA7 perf counter low/high/config/result-control fields, L1 perf counter config/result fields, and TLB/cache busy/parity status bits.
- Reliability and injection state: EDC counts, DED/SEC counters, DSM irritator data, single-write enables, error injection enables, injection delays, FUE testing, error status clearing, and parity error flags.
- Power and clock state: PCTL power-gating enable, deep-sleep allow/override/ignore bitmaps, clock-gating delays, light-sleep setup/hold, soft override/stall override bits, slice DS allowance, and register save ranges/exclusion sets.
- ATC/VM translation cache state: ATC L2 translation request counts, host translation request counts, invalidation mode, cache bank/update/VMID mode, cache data registers, ATS credits, IFIFO transaction limits, and VM L2 cache/PDE/PTE mode bits.

## Dependencies

This header slice depends on the generated AMD ASIC register ecosystem:

- Register address/name macros are expected to live in companion MMHUB headers, typically the matching `*_d.h` file for offsets and base instances. This chunk only supplies shifts and masks.
- Callers rely on local AMDGPU register helper macros/functions to combine these `__SHIFT` and `_MASK` constants with values and register offsets.
- The names encode hardware instances (`MMEA7`, `PCTL1`, `VML1_1`, `VML1PL1`, `VML1PR1`, `ATCL2_1`, `VML2PF1`), so correct use depends on matching the same MMHUB 9.4.1 IP version and instance addressing.
- Many repeated patterns assume consistent pairing of shift and mask macros. Any generated-code consumer that derives field widths from masks also depends on the masks being complete and non-overlapping within each 32-bit register.

## Risks

- The chunk boundaries split register definitions. `MMEA7_ADDRDEC2_RM_SEL_CS23` is incomplete at the start and `VML2PF1_VM_L2_CNTL` is incomplete at the end, so standalone analysis of this chunk cannot verify those full register field sets.
- These macros directly affect low-level hardware programming. Incorrect values in address decode, interleave, client grouping, arbitration, or priority fields can cause memory routing errors, QoS regressions, stalls, or hard-to-debug GPU hangs.
- Power-management fields in `PCTL1_*`, `MMEA7_CGTT_CLK_CTRL`, and `ATCL2_1_ATC_L2_CGTT_CLK_CTRL` can alter deep sleep, power gating, clock gating, and register save behavior. Misuse can leave hardware inaccessible, improperly restored, or unable to enter/exit low-power states.
- EDC/DSM/error-injection controls expose deliberate fault-injection paths and error counter manipulation. Production code must avoid enabling injection or clearing status unintentionally.
- Status fields such as `BUSY`, `PGFSM_CMD_STATUS`, parity error bits, and context-domain busy masks require correct polling semantics outside this header. The mask constants alone do not document whether fields are write-one-to-clear, sticky, or read-only.
- Large repeated bitmaps such as `CID0..CID31`, `DS0..DS16`, and slice `0..4` save-range registers are prone to copy/paste or generation drift. The visible masks appear patterned, but semantic validation requires the source register specification.

## Unresolved Cross-Chunk References

- Previous chunk should contain the missing `MMEA7_ADDRDEC2_RM_SEL_CS23__*__SHIFT` lines and earlier `MMEA7_ADDRDEC2_*` address decoder definitions, including the context for `RM0/RM1/RM2`, `CHAN_BIT`, and row-MSB inversion fields.
- Previous chunks likely define the beginning of the `MMEA7` address block and related register offsets; this slice only sees the tail of that block.
- Next chunk completes `VML2PF1_VM_L2_CNTL` masks after `PDE_FAULT_CLASSIFICATION_MASK` and should contain `CONTEXT1_IDENTITY_ACCESS_MODE_MASK`, `IDENTITY_MODE_FRAGMENT_SIZE_MASK`, `L2_PTE_CACHE_ADDR_MODE_MASK`, and subsequent `VML2PF1` VM L2 registers.
- Register offsets, reset values, access permissions, side effects, and enumerated field meanings are not present in this `sh_mask` slice and must be resolved from companion generated headers or hardware documentation.

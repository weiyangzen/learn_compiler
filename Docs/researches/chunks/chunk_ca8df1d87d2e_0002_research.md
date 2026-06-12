# Chunk Research: chunk_ca8df1d87d2e_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`  
Line range: 2379-4758

## Scope

This chunk is a generated AMD MMHUB 3.0.2 shift/mask header slice. It contains preprocessor constants only: register-field `__SHIFT` values and matching bit `MASK` values. There are no functions, structs, enums, local variables, executable statements, or runtime branches.

The requested range contains 2,173 `#define` lines across 193 register names. It starts inside the tail of `DAGB0_FATAL_ERROR_STATUS4`, covers late `DAGB0_SDP` definitions, most of the `DAGB1` read and SDP register-field masks, the `PCTL` block, MM MC L1 TLB status/perf counter fields, and the beginning of MMVM L2 control/protection-fault fields. The range ends inside `MMVM_L2_CNTL4` after two transaction-limit shift definitions.

## API and Macro Surface

The API surface is the generated macro namespace consumed by AMDGPU MMIO register helpers and register-table code. Each field normally has two compile-time constants:

- `<REGISTER>__<FIELD>__SHIFT`: bit position used when extracting or assembling a field value.
- `<REGISTER>__<FIELD>_MASK`: bit mask used to isolate or update that field.

Visible register groups include:

- Lines 2379-2380: tail of `DAGB0_FATAL_ERROR_STATUS4`, containing only `WADDR_PHASE_MASK` and `NOALLOC_MASK`; the matching shifts and earlier masks are outside this chunk.
- Lines 2381-2424: `DAGB0_SDP_CGTT_CLK_CTRL` and `DAGB0_SDP_LATENCY_SAMPLING`, defining clock-gating delay/hysteresis/override fields and latency sampler selectors for DRAM, GMI, IO, read/write, atomics, and virtual-channel sampling.
- Lines 2425-2928: `DAGB1_RDCLI0` through `DAGB1_RDCLI23`, each with the same read-client layout: `VIRT_CHAN`, `CHECK_TLB_CREDIT`, high/low urgency thresholds, max/min bandwidth enable and value fields, OSD limiter enable, and max outstanding request depth.
- Lines 2929-3218: `DAGB1` read datapath controls: `RD_CNTL`, `RD_IO_CNTL`, `RD_GMI_CNTL`, `RD_ADDR_DAGB`, read clock-gating controls, L1 TLB read clock-gating controls, max-burst and lazy-timer registers for address DAGB channels, virtual-channel controls `RD_VC0_CNTL` through `RD_VC5_CNTL`, IO/GMI VC controls, and miscellaneous control fields.
- Lines 3219-3408: `DAGB1` read credit, pending, override, delay, FIFO, perf counter, L1TLB register access, reserve, and status/control fields. These include read-return credit limits, client pending bitmaps, no-allocate override masks/values, empty/full status, and perf counter selector/enable/clear fields.
- Lines 3409-3687: `DAGB1_SDP` read bandwidth, priority override, read priority, client-to-SDP VC mapping, SDP enable/credits/reserve/error/request/misc/arbiter/clock-gating/latency-sampling fields.
- Lines 3688-4442: address block `mmhub_pctldec`, defining `PCTL_*` control, deep-sleep, power-gating ignore, slice busy/deep-sleep allow, miscellaneous, RENG execution/RAM access, STCTRL save range/exclusion, status, perf counter, and reserved register fields.
- Lines 4443-4475: address block `mmhub_l1tlb_mmvml1pfdec`, defining `MMMC_VM_MX_L1_TLB0_STATUS` through `MMMC_VM_MX_L1_TLB5_STATUS` with `BUSY` and `PEER_REG_ACTIVE` bits.
- Lines 4476-4535: address block `mmhub_l1tlb_mmvml1pldec`, defining L1 perf counter config fields for counters 0-3 and result control fields.
- Lines 4536-4546: address block `mmhub_l1tlb_mmvml1prdec`, defining L1 perf counter low/high result value masks.
- Lines 4547-4758: start of address block `mmhub_mmutcl2_mmvml2pfdec`, defining MMVM L2 control, invalidation, cache, dummy-page-fault, protection-fault control/status/address/default-address, identity aperture, and initial `MMVM_L2_CNTL4` shift fields.

## Control Flow

There is no runtime control flow in this chunk. Inclusion is controlled by the file-level header guard outside the requested range, and each visible line is declarative preprocessor data.

The generated ordering still conveys hardware structure:

- The range finishes `DAGB0` SDP/fatal-status definitions before moving into a full `DAGB1` read client and SDP slice.
- Repeated `DAGB1_RDCLI<n>` blocks share an identical field layout for 24 read clients, enabling downstream code to program client classes consistently by instance.
- `DAGB1` read controls progress from per-client arbitration and address controls into virtual-channel controls, credit accounting, pending/status bitmaps, performance counters, and SDP policy.
- `PCTL` follows with power/deep-sleep, RENG, save/restore, status, and perf counter field definitions.
- L1 TLB status/perf counter fields appear before MMVM L2 cache, invalidation, and protection-fault fields.

Downstream AMDGPU code supplies the real control flow by selecting this ASIC register map, reading or writing registers by offset from sibling headers, and applying these shifts/masks in register update helpers.

## State and Data Semantics

The macros describe hardware-visible MMIO bit layouts rather than C-owned state. State categories visible in this slice include:

- `DAGB0`/`DAGB1` clock-gating state: on-delay, off-hysteresis, light-sleep assertion hysteresis, light-sleep disable, and busy override bits for SDP, read, and L1TLB-facing blocks.
- `DAGB1` read-client arbitration state: virtual-channel selection, TLB credit checks, urgency thresholds, max/min bandwidth limiters, OSD limiter enablement, and maximum OSD depth for 24 clients.
- `DAGB1` read routing and QoS state: IO/GMI controls, address DAGB per-VC assignment, VC backpressure, timeout/aging behavior, burst and lazy-timer controls, and per-VC maximum OSD limits.
- `DAGB1` credit and pending state: TLB/read-return credits, client pending bitmaps for ask/go/global-send/TLB/OARB/DF/OSD paths, FIFO empty/full indication, credit-full status, and no-allocate override state.
- `DAGB1_SDP` state: bandwidth controls, priority override and per-client priority fields, read-client to SDP VC mapping, enable bits, credit/reserve pools, error status including header fields and fatal/nonfatal flags, request ordering/timeout controls, and arbiter weights/thresholds.
- `PCTL` state: global and in-band deep-sleep control, power-gating ignore masks, per-slice DAGB busy inputs and deep-sleep allow masks, RENG execution and RAM index/data access, save/restore ranges and exclusions, power-controller status, and PCTL perf counter controls/results.
- `MMMC_VM_MX_L1` state: L1 TLB busy/peer register active status and L1 perf counter event-selection/result-control fields.
- `MMVM_L2` state: L2 enablement, identity access mode, fragment sizes, PTE/PDE cache settings, invalidation controls, cache bank/update/force-miss settings, busy/domain status, dummy-page fault address controls, protection-fault defaults, no-retry/retry interrupt masks, active page migration bits, fault status decoding, and logical/physical page address fields.

The numeric masks are part of the hardware ABI. Many full-width address fields use `0xFFFFFFFFL`; high address halves use narrow 4-bit masks; bitmap fields commonly span multiple clients or domains.

## Dependencies

This header slice depends on adjacent generated AMD MMHUB register headers and AMDGPU register-access infrastructure:

- Matching MMHUB 3.0.2 offset definitions, likely in the sibling `mmhub_3_0_2_offset.h`, provide the register addresses for these field masks.
- AMDGPU register helpers combine register offsets with `__SHIFT` and `MASK` constants to build read/modify/write values.
- Runtime MMHUB, VM, memory-controller, power-management, and performance-counter code determines when each register is accessed and what field values are legal for the ASIC.
- Adjacent chunks of this same oversized header are required because this range begins in the middle of `DAGB0_FATAL_ERROR_STATUS4` and ends in the middle of `MMVM_L2_CNTL4`.
- Hardware documentation or generated register databases are needed to interpret enumerated field values such as virtual channel IDs, urgency levels, bandwidth encodings, RENG commands, perf event selectors, cache modes, and protection-fault status codes.

## Risks and Edge Cases

- The chunk boundaries split two logical registers. Line 2379 only contains the last two masks for `DAGB0_FATAL_ERROR_STATUS4`, and line 4758 stops before most `MMVM_L2_CNTL4` masks and later fields.
- Manual edits to generated shifts or masks can compile cleanly while corrupting MMIO access. A wrong mask width or shift can silently alter unrelated hardware fields.
- Repeated `DAGB1_RDCLI0` through `DAGB1_RDCLI23` layouts are easy to confuse. Instance suffixes identify different read clients; copy/paste changes across clients must preserve the suffix and identical field layout.
- Some masks encode packed bitmaps over many clients, VM domains, groups, or status sources. Treating them as single-bit controls would lose information.
- Multi-word address fields are split into low 32-bit and high 4-bit registers. Consumers must combine the correct `LO32` and `HI32` fields and distinguish logical page addresses from physical page addresses or offsets.
- Protection-fault control fields include both default fault enablement and interrupt/crash policy bits. Misprogramming these masks can change retry/no-retry fault reporting, active page migration behavior, or crash-on-fault behavior.
- Perf counter config/result fields are declarative here only. Their actual event semantics and clear/enable timing are not visible in this header slice.
- Clock-gating and deep-sleep fields are hardware timing-sensitive. Values such as delay, hysteresis, and override bits should not be inferred from mask width alone.

## Unresolved Cross-Chunk References

- The preceding chunk is required to complete `DAGB0_FATAL_ERROR_STATUS4`, including `PRI`, `CHAIN`, `FULL`, `DROP`, `WADDR_PHASE`, and `NOALLOC` shift definitions plus earlier masks.
- The previous chunk also contains earlier `DAGB0` read/client/fatal-error context needed to compare `DAGB0` and `DAGB1` layouts.
- The following chunk is required to complete `MMVM_L2_CNTL4`, including the remaining shift definitions and all masks for `L2_CACHE_4K_PARTITION_COUNT`, `VMC_TAP_*`, IFIFO transaction limits, `BPM_CGCGLS_OVERRIDE`, `GC_CH_FGCG_OFF`, and VFIFO controls.
- Later chunks are needed for subsequent MMVM L2 registers such as group real-time class masks, additional invalidation/protection controls, VM context fields, or other MMHUB L2 state not visible here.
- Runtime users are outside this header slice. The merged per-file research should connect these macros to AMDGPU MMHUB initialization, VM fault handling, TLB/cache invalidation, perf counter programming, power/deep-sleep control, and DAGB read-client QoS setup.

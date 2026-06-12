# Chunk Research: chunk_d585d0f90394_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`
Line range: 7098-9515

## Scope

This chunk is a generated AMD MMHUB 9.3.0 register bitfield header segment. It contains C preprocessor constants only: `#define` shift positions and masks for MMHUB DSM, power-control, L1/L2 translation, VM context, invalidate-engine, and page-table address registers. There are no functions, structs, inline helpers, conditionals, or executable control flow in this range.

The range starts mid-register in the tail of `MMEA1_DSM_CNTL` and ends mid-family after `VM_CONTEXT1_PAGE_TABLE_START_ADDR_LO32`, so the source slice is not a complete register catalog by itself.

## APIs And Macros Defined

- Tail of `MMEA1_DSM_CNTL`: remaining shift/mask macros for GMI read/write command/data memory DSM irritator data and single-write controls, plus masks for DRAM read/write, return tag memory, and GMI paths.
- `MMEA1_DSM_CNTLA`, `MMEA1_DSM_CNTL2`, and `MMEA1_DSM_CNTL2A`: bit layouts for DSM page/command/data memory irritator data, single-write enables, error-injection enables, inject-delay selectors, and the shared `INJECT_DELAY` field for `MMEA1_DSM_CNTL2`.
- `MMEA1_CGTT_CLK_CTRL`, `MMEA1_EDC_MODE`, `MMEA1_ERR_STATUS`, and `MMEA1_MISC2`: masks/shifts for clock-gating timing/overrides, EDC mode flags, SDP read/write response error status and clear/busy flags, plus arbitration and priority controls.
- `mmhub_pctldec` block: `PCTL_MISC`, `PCTL_MMHUB_DEEPSLEEP`, `PCTL_MMHUB_DEEPSLEEP_OVERRIDE`, `PCTL_PG_IGNORE_DEEPSLEEP`, and `PCTL_PG_DAGB` define deep-sleep, override, ignore, DAGB, idle-threshold, SDP-ack-ignore, and command-status fields.
- Per-PCTL instances `PCTL0`, `PCTL1`, and `PCTL2`: repeated register-engine RAM index/data/execute fields, misc execution controls, state-controller register-save ranges, and exclusion sets.
- `mmhub_l1tlb_vml1dec` and L1 performance blocks: `MC_VM_MX_L1_TLB0_STATUS` through `TLB7_STATUS`, `MC_VM_MX_L1_PERFCOUNTER0_CFG` through `PERFCOUNTER3_CFG`, result controls, and low/high counter result registers.
- `mmhub_utcl2_atcl2dec`: `ATC_L2_CNTL*`, cache-data, status, miscellaneous clock-gating, memory light-sleep, and clock-control macros for ATC L2 translation/cache behavior.
- `mmhub_utcl2_vml2pfdec`: `VM_L2_CNTL*`, status, dummy-page-fault controls/address, protection-fault controls/status/address/default address, identity-aperture and physical-offset registers, MM group real-time class bitmap, reserved-client bank selectors, parity controls, and L2 clock-control macros.
- `mmhub_utcl2_vml2vcdec`: `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`, `VM_CONTEXTS_DISABLE`, invalidate engine semaphore/request/ack/address-range registers for engines 0-17, page-table base-address registers for VM contexts 0-15, and the beginning of page-table start-address registers for contexts 0 and 1.

These macros are the public compile-time interface of this header. Consumers combine `*_MASK` and `*__SHIFT` constants with register offsets from companion offset headers and low-level register access helpers.

## Control Flow

There is no runtime control flow. The only organization is declarative:

- Comments name hardware registers and address blocks.
- Each field is represented by a shift constant, a mask constant, or both.
- Repeated hardware instances are expanded into distinct macro names rather than generated with C loops or helper macros.

Driver code outside this chunk supplies all sequencing: programming power-gating controls, reading error status, configuring VM context registers, issuing invalidate requests, and polling invalidate acknowledgements.

## State And Data Model

The state represented here is MMHUB hardware register state, not C storage owned by the header.

- `MMEA1_*` fields model DSM/error-injection controls, clock-gating overrides, EDC behavior, SDP error status, and arbitration settings for the MMEA1 path.
- `PCTL_*` fields model MMHUB power-controller state such as deep-sleep eligibility, overrides, DAGB-related power-gating, register save/restore ranges, and register-engine execution controls.
- `MC_VM_MX_L1_*` fields expose L1 TLB status and performance-counter configuration/result registers.
- `ATC_L2_*` fields model ATS/ATC L2 request credits, cache invalidate/update modes, cache data readback fields, parity status, and clock/power settings.
- `VM_L2_*` fields model VM L2 cache enablement, page-table cache policies, fault classification/reporting, dummy/default page handling, identity aperture translation, bank selection, parity injection/checking, and real-time class grouping.
- `VM_CONTEXT*_CNTL` fields repeat the same per-VMID/page-table context controls: context enable, page-table depth/block size, retry behavior, and per-fault interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute faults.
- `VM_INVALIDATE_ENG*_REQ`, `*_ACK`, `*_SEM`, and `*_ADDR_RANGE_*` fields represent the VM invalidation protocol surface: per-VMID request bitmap, flush type, L2/L1 PTE/PDE invalidation selects, protection-fault-status-address clear, completion acknowledgement, semaphore state, and optional logical-page address range.
- `VM_CONTEXT*_PAGE_TABLE_BASE_ADDR_*` and the visible start-address registers hold split low/high 32-bit page-directory-entry and logical-page-number fields.

## Dependencies

- This header depends only on the C preprocessor and include guards defined elsewhere in the same file. The chunk itself introduces no include directives.
- It is meaningful only with companion MMHUB register offset definitions, especially `mmhub_9_3_0_offset.h`, and with AMDGPU register access code that knows which MMHUB 9.3.0 register instance to read or write.
- Macro naming follows the AMD generated register-header convention: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The numeric constants assume a 32-bit register field model. Masks use `L` suffixes and are intended to be composed into register values using unsigned integer operations.
- The repository search found this exact MMHUB 9.3.0 header appears isolated to the generated include directory; direct consumers may be generated tables or platform-specific code not in the visible source slice.

## Risks And Invariants

- Because this is generated hardware ABI data, hand edits are risky. A single wrong mask or shift silently programs the wrong hardware bit.
- The chunk begins without the `//MMEA1_DSM_CNTL` register comment and without the earlier `MMEA1_DSM_CNTL` fields. Merged analysis must combine this with the previous chunk before treating that register as complete.
- The chunk ends before the rest of `VM_CONTEXT*_PAGE_TABLE_START_ADDR_*` and likely before page-table end-address or other context address registers. Consumers need the following chunk for the full page-table address programming surface.
- Repeated instances must remain bit-identical where hardware expects symmetry. `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`, invalidate engines 0-17, and PCTL0-2 groups are easy places for generator or copy/paste drift to hide.
- `*_HI32` fields often expose only high logical/physical page-number bits, while `PAGE_TABLE_BASE_ADDR_HI32` exposes a full 32-bit high page-directory-entry field. Callers must not assume all high halves use the same mask width.
- Some fields are operationally dangerous if misused: DSM error injection, parity force controls, fault-default behavior, protection-fault clearing, invalidate request bits, and clock/power overrides can affect memory correctness or diagnosability.
- `VM_CONTEXTS_DISABLE` uses one bit per context 0-15. Its semantics are inverted relative to `VM_CONTEXT*_CNTL__ENABLE_CONTEXT`, so composed code must avoid treating both as equivalent enable bits.
- Invalidate request and acknowledgement registers are per-engine. Software must use matching `REQ`, `ACK`, `SEM`, and address-range macros for the same engine index.

## Unresolved Cross-Chunk References

- The earlier part of `MMEA1_DSM_CNTL` is before line 7098.
- The file-level include guard, generated-header provenance, and any earlier address blocks are outside this chunk.
- Register offsets, register instance bases, and any SOC-specific accessors for these masks are outside this chunk, likely in companion offset headers and AMDGPU MMHUB/GMC code.
- The continuation of `VM_CONTEXT1_PAGE_TABLE_START_ADDR_*` and subsequent VM context address registers is after line 9515.
- Runtime consumers that decide field values, ordering, locking, polling timeouts, and hardware feature availability are not visible in this declarative header segment.

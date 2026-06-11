## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a register bitfield macro header for AMD MMHUB 9.4.1 hardware blocks. It defines `__SHIFT` and `_MASK` constants used by driver code to pack, unpack, read, and write MMHUB register fields without hard-coded bit arithmetic. The excerpt begins mid-definition and ends mid-register, so it is only a partial view.

Important symbol groups visible:

- `MMEA7_*`: memory-system/address decode and arbitration controls, including address remap selection, DRAM/GMI hash interleave controls, IO client-to-group maps, read/write combine flush timers, IO priority aging/queuing/fixed/urgency coefficients, urgency masks for CIDs 0-31, SDP arbitration, credits, VC reserves, request controls, latency sampling, perf counters, EDC counters/modes, DSM/error injection controls, clock-gating controls, and error status.
- `PCTL1_*`: power/control block fields for `mmhub_pctldec1`, including page-gating enable, deep sleep allow/override/ignore masks, slice-specific deep sleep allowance, DAGB busy configuration, UTCL2/slice miscellaneous control, RENG execute/RAM index/data, and register-save range/exclusion fields.
- `VML1_1_*`: L1 TLB status fields for TLB0 through TLB7, mainly `BUSY` and `FOUND_PARITY_ERRORS`.
- `VML1PL1_*` and `VML1PR1_*`: L1 perf counter configuration/result fields, including selector ranges, mode, enable, clear, start/stop triggers, counter low/high, and compare value.
- `ATCL2_1_*`: ATC L2 control/status/cache fields, including translation request counts, cache invalidation mode, bank select, cache update mode, cache data registers, parity status, clock gating, memory light sleep, DSM injection/count controls, IFIFO transaction limits, and RT class grouping.
- `VML2PF1_VM_L2_CNTL`: begins VM L2 control definitions but is cut off before the field list completes.

Dependencies are purely preprocessor-level: these macros are intended to be included by AMDGPU/MMHUB implementation code that already knows register addresses and uses these field masks with MMIO helpers. There are no functions, types, includes, or runtime logic in this visible chunk.

Integration role: this file is ABI/binary-tooling-relevant because each mask and shift encodes a hardware register contract. Any consumer writing register values depends on exact bit positions. The `addressBlock` comments group fields by hardware sub-block and instance suffixes such as `:1`, helping generated register code and driver authors map macros to MMHUB instances.

Risks:

- Off-by-one shifts or masks would silently corrupt hardware programming.
- Many patterns are repeated across read/write paths, slices, CIDs, VCs, and TLB instances; copy-generation errors are plausible and hard to spot manually.
- Several fields use full-width or high-bit masks such as `0xFFFFFFFFL`, `0x80000000L`, and `0xFF000000L`; signedness assumptions depend on consuming code using unsigned register values safely.
- The chunk boundary hides surrounding include guards, register address definitions, and the rest of `VML2PF1_VM_L2_CNTL`, so completeness cannot be assessed from this excerpt.

Study notes: treat this as generated hardware-description data, not hand-authored logic. When reading driver code that uses these macros, pair each `*_MASK` with its matching `*__SHIFT`; validate writes by checking mask width and whether fields are single-bit flags, packed small enums, counters, or full register payloads. The major themes in this chunk are MMHUB memory arbitration/QoS, error detection and injection, power/deep-sleep control, TLB/cache status, and performance counter plumbing.

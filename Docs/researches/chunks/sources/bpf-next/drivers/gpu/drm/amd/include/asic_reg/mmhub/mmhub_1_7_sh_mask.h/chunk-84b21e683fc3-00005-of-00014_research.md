## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

Partial view of an AMDGPU MMHUB 1.7 register bitfield header. This chunk is generated-style C preprocessor data: `#define` constants for register field shifts and masks, not executable logic. It supports low-level MMIO programming by giving driver code stable names for packing, extracting, and updating hardware register fields.

Important symbol families visible:

- `DAGB5_*`: fields for DAGB5 read/write arbitration, virtual channels, client credits, bandwidth windows, lazy timers, OSD limits, TLB credits, pending/busy status, snoop override, fatal error status, FIFO/credit fullness, perf counters, and L1TLB register controls.
- `DAGB5_WRCLI0` through `DAGB5_WRCLI15`: repeated per-write-client configuration with `VIRT_CHAN`, `CHECK_TLB_CREDIT`, urgency thresholds, max/min bandwidth controls, and max outstanding request fields.
- `DAGB5_RD_VC0_CNTL` through `DAGB5_RD_VC7_CNTL` and `DAGB5_WR_VC0_CNTL` through `DAGB5_WR_VC7_CNTL`: repeated virtual-channel credit and bandwidth limiter fields.
- `MMEA0_*`: begins an `addressBlock: mmhub_ea_mmeadec0` section covering DRAM/GMI client-to-group maps, group-to-VC maps, lazy request accumulation, CAM controls, page burst limits, priority aging/queuing/fixed/urgency policies, urgency masking, and address normalization base/limit/offset/hole registers.
- Address normalization fields such as `MMEA0_ADDRNORM_BASE_ADDR*__BASE_ADDR_MASK`, `LIMIT_ADDR_MASK`, `DST_FABRIC_ID_MASK`, interleave controls, legacy MMIO hole enable, and DRAM/GMI hole control fields describe fabric address range routing metadata.

Dependencies are implicit: consumers are AMDGPU DRM/MMHUB code that includes this header alongside matching register address headers. The constants use Linux-kernel-compatible C macros and 32-bit `L`-suffixed mask literals. There are no functions, structs, includes, or compile-time checks visible in this chunk.

Integration role: this file is part of the ASIC register ABI between the kernel driver and AMD GPU hardware. Runtime code likely combines these masks/shifts with register read-modify-write helpers to program arbitration, memory routing, performance counters, error reporting, and address decode behavior for MMHUB 1.7. The regular naming scheme lets higher-level driver code avoid hard-coded bit positions.

Risks:

- Any incorrect mask or shift can silently program the wrong hardware bits, causing memory routing errors, hangs, false error reporting, or broken performance tuning.
- Many repeated blocks differ only by index or subsystem prefix; copy/generated-data errors are hard to spot manually.
- Several fields consume high bits, including full-register masks like `0xFFFFFFFFL`; signedness assumptions should be avoided in consuming code.
- This is a partial chunk, so include guards, provenance comments, register addresses, and nearby related definitions are not visible.

Study notes:

- Treat each macro pair as `FIELD__SHIFT` plus `FIELD_MASK`; values should be written as `(value << SHIFT) & MASK`.
- DAGB5 appears focused on data/address gateway arbitration and credit accounting for read/write clients and virtual channels.
- MMEA0 appears focused on memory fabric decode and priority policy for DRAM and GMI paths.
- Repetition is structural: client maps pack 16 2-bit CIDs per register; VC maps pack 3-bit group VC selections; quantum/page thresholds often pack four 8-bit fields.

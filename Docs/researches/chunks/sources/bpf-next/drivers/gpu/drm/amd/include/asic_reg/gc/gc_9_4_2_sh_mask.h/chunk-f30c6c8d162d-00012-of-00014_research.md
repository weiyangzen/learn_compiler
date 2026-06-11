## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 9.4.2 shader/texture/cache/MMU blocks. It contains only `#define` constants for register field shifts and masks; there are no functions, types, includes, or executable logic visible.

Important symbol groups visible:

- `SQ_IMG_RSRC_WORD[2-7]` and `SQ_IMG_SAMP_WORD[0-3]`: image resource and sampler descriptor fields such as dimensions, mip levels, swizzle/type, array/meta fields, LOD, filtering, border color, compression, and coordinate behavior.
- `SQC_*_UTCL1_*`: instruction/data cache UTCL1 control/status fields for GPUVM defaults, permission/response modes, invalidation, force miss/order, FIFO/cache reduction, EDC disable, VMID perf filters, and fault/retry/PRT detection.
- `TCP_*`, `TCI_*`, `TCC_*`, `TCA_*`, `TCX_*`: texture/cache pipeline controls, status, channel steering, cache policy, volatile policy, clock-gating controls, EDC counters, DSM/error-injection controls, soft reset, writeback/invalidate status, and perf counter filters.
- `TCP_WATCH[0-3]_*`: watchpoint address/control fields including address high/low, mask, VMID, ATC, mode, and valid bit.
- `TD_*` and `TA_*`: texture data/address block status, credits, feature controls, determinism-related controls, scratch registers, DSM/error injection, and EDC counters.
- `ATC_L2_*`, `L2TLB_*`, `UTC_GPUVA_*`, `VM_L2_*`: address translation/L2 TLB/VM L2 control, cache data, perf counters, translation assist request/response, cache invalidation, protection fault controls/status, dummy fault address, identity aperture, and physical offset fields.

Dependencies are implicit: consumers must combine these masks/shifts with matching register address definitions from companion AMD ASIC register headers. The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the already-shifted bit mask. Callers are expected to use kernel register helpers or manual mask/shift operations elsewhere.

Integration role: this file is ABI/binary-tooling relevant because it describes hardware register layouts. Driver code, diagnostics, perf tooling, reset paths, cache/TLB invalidation, VM fault handling, and error-injection/debug paths can depend on these exact constants to program or decode MMIO/register values for GC 9.4.2 hardware.

Risks:

- The chunk begins mid-definition and ends truncated, so file guards, includes, full register coverage, and generation provenance are not visible.
- Constants are raw preprocessor macros with no type safety; incorrect pairing of a mask with a different register field would compile.
- Several masks use high bits such as `0x80000000L` and `0xFFFFFFFFL`; downstream code should avoid signedness assumptions when shifting/comparing.
- Some macro names preserve hardware/spec spelling, including apparent typos like `RETRUN_BUFFER_LEVEL_BUBBLE_THRESHOLD`; these should not be “fixed” casually because external/generated consumers may rely on exact names.
- Many register groups repeat similar layouts, especially perf counters and DSM/error-injection controls; copy/paste edits are high risk.

Study notes: treat this header as hardware schema, not hand-authored business logic. Read it alongside the matching register-offset header and the AMD driver code that uses these macros. For learning, trace one path each for VM fault decode, cache/TLB invalidation, texture sampler/resource setup, and perf counter setup to see how `_SHIFT` and `_MASK` macros become actual register writes or status decodes.

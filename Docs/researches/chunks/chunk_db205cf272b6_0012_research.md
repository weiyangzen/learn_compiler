# Chunk Research: chunk_db205cf272b6_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`  
Line range: 27054-29435

## Scope

This chunk is a generated AMD GPU GC 9.4.2 register field-mask header segment. It exports preprocessor constants only: `*_SHIFT` bit positions and `*_MASK` bit masks for fields in shader queue descriptors, texture/cache blocks, UTCL1/UTCL2 translation controls, performance counters, and VM L2 fault/status registers. There are no functions, structs, inline helpers, side effects, or executable statements in this chunk.

The chunk begins in the middle of `SQ_IMG_RSRC_WORD3` and ends in the middle of `VM_L2_MM_GROUP_RT_CLASSES`, so both boundary registers depend on adjacent chunks for complete field coverage.

## APIs And Exports

The public API is the macro namespace consumed by AMDGPU driver code that programs or decodes hardware registers. Each register block follows a regular pattern:

- `REGISTER__FIELD__SHIFT`: zero-based bit offset used when packing or extracting a field.
- `REGISTER__FIELD_MASK`: field mask in the register word, generally suffixed with `L` and sized for 32-bit register values.
- Comment-only register labels such as `//TCC_CTRL` and address-block markers such as `// addressBlock: gc_tcdec` group related macros but do not define C symbols.

Major exported groups visible in this chunk:

- SQ descriptor fields: partial `SQ_IMG_RSRC_WORD3`, `SQ_IMG_RSRC_WORD4` through `SQ_IMG_RSRC_WORD7`, `SQ_IMG_SAMP_WORD0` through `SQ_IMG_SAMP_WORD3`, scratch words, and `SQ_M0_GPR_IDX_WORD`.
- SQC UTCL1 controls/status: instruction and data cache UTCL1 control words and status bits for VM response behavior, invalidation, force-miss behavior, FIFO/cache size reduction, and detected fault/retry/PRT conditions.
- `gc_tcdec`: TCP invalidation/status/channel steering/address config, TCP EDC counters, TC L1/L2 load/store/atomic policy tables, volatile policy flags, TCI/TCC/TCA/TCX control, DSM/error-injection, EDC counters, soft reset, writeback/invalidate, and burst controls.
- `gc_tcpdec`: TCP watchpoint address/control registers, GATCL1 controls and EDC/DSM fields, UTCL1 controls/status, TCP DSM controls, and TCP performance counter filters.
- `gc_tpdec`: TD and TA status, EDC, DSM, scratch, feature, and control fields for texture data/address paths.
- `gc_utcl2_atcl2dec`: ATC L2 control, cache data, status, clock-gating, memory light-sleep, DSM index/control, active transaction limits, and real-time class grouping.
- `gc_utcl2_atcl2pfcntldec` and `gc_utcl2_atcl2pfcntrdec`: ATC L2 performance counter config/result-control and low/high counter result fields.
- `gc_utcl2_l2tlbdec`, `gc_utcl2_l2tlbpldec`, and `gc_utcl2_l2tlbprdec`: L2 TLB status, translation-assist request/response fields, performance counter config/result-control, and counter result fields.
- `gc_utcl2_vml2pfdec`: VM L2 controls, status, dummy-page fault controls, protection fault controls/status/address/default-address fields, context identity apertures, identity physical offsets, L2 transaction limits, and partial MM group RT class fields.

## Control Flow

There is no runtime control flow. Inclusion flow is controlled by the C preprocessor: any C translation unit including this header receives these macro definitions. Downstream code controls behavior by combining these constants with register read/modify/write operations, register initialization tables, debugging decoders, or fault reporting paths.

The only structural flow is textual:

1. Register comments introduce a logical register.
2. One or more `*_SHIFT` macros list field offsets.
3. Matching `*_MASK` macros list the corresponding bit masks.
4. Address-block comments split the chunk into hardware decode blocks.

## State Represented

The macros describe hardware state layout, not software-owned state. The represented state includes:

- Image resource and sampler descriptor packing for shader-visible resources: destination component selection, base/last mip levels, swizzle mode, resource type, depth, pitch, metadata address bits, compression, lost color/alpha bits, clamp modes, filters, LOD ranges/biases, border color selection, and scratch offsets.
- UTCL1 and UTCL2 translation/cache behavior: GPUVM defaults, permission mode, response mode, invalidation controls, snoop/force-ack behavior, line-valid/status bits, fragment sizing, cache update policy, VMID mode, LRU update, clock gating, light-sleep timing, and cache DSM controls.
- TCP/TCC/TCA/TCX cache and fabric state: invalidation, busy flags, channel steering, cache address layout, policy tables, volatile policy flags, FIFO depths, clock modes, writeback/invalidation, soft reset, EDC counters, redundancy, and DSM/error-injection controls.
- Texture pipe state: TD/TA busy and FIFO-empty status, control toggles, feature enables, scratch registers, DSM/error-injection fields, and EDC counters.
- Performance counter state for ATC L2 and L2 TLB blocks: event selection, event ranges, modes, enable/clear bits, result select/start/stop triggers, saturation behavior, and low/high counter values.
- VM L2 fault and address-translation state: L2 busy/domain busy flags, parity flags, dummy-page fault controls, protection fault defaults, no-retry/PRT interrupt client masks, retry interrupt enable, fault status fields, fault/default addresses, identity aperture bounds, identity physical offset, transaction limits, clock-gating override, and real-time class bit assignments.

## Dependencies

This header depends on exact agreement with the GPU register specification for GC 9.4.2. The masks are meaningful only when paired with matching register address definitions, typically from sibling generated headers in the same ASIC register tree, and with AMDGPU helper code that applies `SHIFT` and `MASK` values to 32-bit MMIO register values.

The chunk has no C include dependencies of its own, but users usually depend on common bitfield idioms such as masking, shifting, and read/modify/write register helpers. Because the symbols are global preprocessor macros, name uniqueness across included ASIC headers is required.

## Risks

- Any incorrect shift or mask silently programs the wrong hardware bits or decodes status/fault data incorrectly. Risk is highest for fault controls, interrupt masks, cache invalidation, clock-gating, and error-injection fields.
- Several registers use dense repeated fields, such as policy tables, EDC counters, and MM group RT classes. These are easy to corrupt with off-by-one generation errors.
- Some fields occupy the top bit (`0x80000000L`) or full 32-bit masks (`0xFFFFFFFFL`). Consumers must use unsigned-width-safe arithmetic and avoid sign-extension surprises on platforms where plain `long` size or signedness assumptions leak into expressions.
- The header exposes hardware diagnostic and injection controls (`DSM`, `ENABLE_ERROR_INJECT`, `SELECT_INJECT_DELAY`, `TEST_FUE`). Incorrect use outside guarded debug/RAS paths could perturb hardware behavior.
- The chunk includes many similarly named TCP/TCC/TCI/TCA/TCX and ATC/VM fields. Misusing a mask from a neighboring block can compile successfully while targeting an incompatible register layout.
- Because this is a partial chunk of a very large generated file, local review alone cannot prove duplicate macro consistency or full register coverage.

## Unresolved Cross-Chunk References

- `SQ_IMG_RSRC_WORD3` starts before line 27054. This chunk contains `DST_SEL_Z`, `DST_SEL_W`, `BASE_LEVEL`, `LAST_LEVEL`, `SW_MODE`, `TYPE`, and the full visible mask set, but earlier `DST_SEL_X/Y` shift definitions and the register heading are in the prior chunk.
- `SQ_IMG_RSRC_WORD0` through `SQ_IMG_RSRC_WORD2` are outside this chunk but are part of the same image resource descriptor family and should be merged with this chunk for a complete descriptor summary.
- The `gc_tcdec`, `gc_tcpdec`, `gc_tpdec`, `gc_utcl2_*`, and `gc_utcl2_vml2pfdec` address-block markers indicate this chunk is one slice of a larger generated register namespace; related register address definitions and enum values are expected in sibling headers or earlier/later chunks.
- `VM_L2_MM_GROUP_RT_CLASSES` continues after line 29435. This chunk includes shifts through `GROUP_30_RT_CLASS`; `GROUP_31_RT_CLASS` and the corresponding masks continue in the next chunk.
- Any downstream semantic interpretation of field values, such as legal `PERF_MODE`, `CACHE_INVALIDATE_MODE`, clamp/filter encodings, fault reason encodings, or GPUVM response modes, is not present in this mask header and must be resolved from generated enum headers, hardware documentation, or call sites.

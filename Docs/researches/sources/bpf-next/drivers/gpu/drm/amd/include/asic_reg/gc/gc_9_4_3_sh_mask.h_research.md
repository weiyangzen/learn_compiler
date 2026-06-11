# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Chunk count: 13

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h/chunk-d1159d815f9f-00001-of-00013_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h/chunk-d1159d815f9f-00002-of-00013_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h/chunk-d1159d815f9f-00003-of-00013_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h/chunk-d1159d815f9f-00004-of-00013_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h/chunk-d1159d815f9f-00005-of-00013_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h/chunk-d1159d815f9f-00006-of-00013_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h/chunk-d1159d815f9f-00007-of-00013_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h/chunk-d1159d815f9f-00008-of-00013_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h/chunk-d1159d815f9f-00009-of-00013_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h/chunk-d1159d815f9f-00010-of-00013_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h/chunk-d1159d815f9f-00011-of-00013_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h/chunk-d1159d815f9f-00012-of-00013_research.md` |
| 13 | 3145728-3378511 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h/chunk-d1159d815f9f-00013-of-00013_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d1159d815f9f-00001-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

**Purpose:** Partial view of an AMD GPU register bitfield mask/shift header for GC 9.4.3. It contains C preprocessor definitions only: each hardware register field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible chunk starts with an MIT-style AMD copyright/license block and an include guard `_gc_9_4_3_SH_MASK_HEADER`.

**Important symbols/configuration:** The visible address blocks are `xcd0_gc_grbmdec`, `xcd0_gc_cpdec`, `xcd0_gc_padec`, and the start of `xcd0_gc_sqdec`. Major register groups include:
- `GRBM_*`: graphics register bus manager status, read/write/IOV error reporting, soft reset bits, trap/scratch registers, power control, fence ranges.
- `CP_*`: command processor debug/status/busy/stall registers, MEC/ME controls, ring buffer pointers, ROQ/STQ/MEQ/CEQ queue state, interrupt debug flags.
- `VGT_*`, `IA_*`, `WD_*`, `PA_*`: geometry/input assembly/work distributor/primitive assembly/scanner controls, cache invalidation, FIFO sizes, binning event controls, UTCL1 GPUVM controls.
- `SQ_*`, `SQC_*`, `LDS_*`, `SH_*`: shader queue/config/cache/LDS/runtime/debug/UTCL1 controls and status fields.

**Dependencies:** This header has no includes and defines no functions or types. It depends on consumers knowing the corresponding register addresses from companion ASIC register headers. The macro naming convention is designed for driver helpers that compose/extract bitfields from MMIO register values.

**Integration role:** This is hardware-description source used by AMDGPU/DRM code to read, write, mask, and decode GC 9.4.3 registers. It is effectively part of the driver’s hardware ABI layer: the C driver logic can remain symbolic while register layouts stay centralized in generated headers.

**Risks:** Incorrect masks/shifts can cause silent hardware misprogramming, especially around reset/halt fields such as `GRBM_SOFT_RESET`, `CP_ME_CNTL`, and `CP_MEC_CNTL`, or VM/cache invalidation fields like `SQ_UTCL1_CNTL1` and `PA_UTCL1_CNTL1`. Some fields are marked reserved/spare/obsolete; writing them without hardware guidance may be unsafe. This chunk ends mid-definition at `SQ_UTCL1_CNTL2__FORCE_SNOOP_MASK`, so the file is incomplete here and later fields cannot be assessed.

**Study notes:** Treat each register block as a bitfield map, not behavior implementation. Pair every `*_SHIFT` with its matching `*_MASK`; multi-bit masks show field width and placement. The address block comments group related hardware units but do not provide addresses. For practical use, study this alongside the matching register-offset header and the driver code that calls register field helpers.

### Chunk 2: `chunk-d1159d815f9f-00002-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 9.4.3 shader/SPI blocks. It contains only C preprocessor constants, mostly paired `__SHIFT` and `_MASK` definitions for extracting or composing fields in 32-bit hardware registers and packed SQ instruction/resource words.

Important visible symbol groups include:

- `SQ_*`: shader queue/control definitions for UTCL1 fault/retry/PRT status, FED interrupt status, shader trap base/memory addresses, debug controls, indirect register indexing, SQ commands, timestamps, EDC counters, thread trace token formats, wave execution address words, buffer/image/sampler resource descriptors, scratch descriptors, and many instruction encodings such as `SQ_DS_*`, `SQ_EXP_*`, `SQ_FLAT_*`, `SQ_MIMG_*`, `SQ_MTBUF_*`, `SQ_MUBUF_*`, `SQ_SMEM_*`, `SQ_SOP*`, `SQ_VOP*`.
- `SQC_*`: shader cache control/status and EDC/error reporting definitions, including DSM/error-injection controls, instruction/data cache UTCL1 controls, UE/CE EDC status words, and cache fault status.
- `LDS_*`, `SP0_*`, `SP1_*`: repeated UE/CE error status layouts for LDS and shader processor instances.
- `SX_*`: export/debug block fields, including busy/debug status.
- `SPI_*`: shader processor interpolator/dispatch-related controls, EDC counters, busy flags, CU enable masks, wave lifetime controls/status, load-balance counters, GDS credits, export/scoreboard buffer sizing, and active wave counters.

Dependencies are implicit rather than expressed: consumers include this header to avoid hard-coded bit positions when programming or decoding AMDGPU MMIO/register state. The constants are intended to be combined with other register-address headers and normal AMDGPU helpers/macros that shift, mask, read, and write register values. No functions, structs, includes, or conditional compilation are visible in this chunk.

The integration role is ABI/binary-tooling-relevant: these definitions encode the hardware contract for GC 9.4.3 registers and packed GPU instruction/resource formats. Driver code, debug tooling, fault handling, performance tracing, and register dump decoders depend on exact masks and shifts matching silicon documentation.

Risks and caveats:

- This is a partial file view: it begins mid-definition and ends at a truncated `SPI_CSQ_WF_ACT...` line, so file guards, includes, register address definitions, and later fields are unavailable here.
- Several fields are hardware-sensitive controls such as error injection, cache invalidation, fault handling, debug halt, memory protection overrides, and shader command controls. Incorrect writes could hang the GPU, corrupt execution state, or hide/report faults incorrectly.
- Some names appear duplicated by block family, such as `SQ_EDC_CNT`, `SQC_EDC_CNT`, and repeated UE/CE status layouts. Consumers must use the exact register prefix and not assume same semantics across blocks.
- Masks use `L`-suffixed constants and are generally 32-bit layouts; code should avoid sign-extension surprises when storing in signed long on unusual build targets, though Linux driver code typically uses fixed-width unsigned register values.

Study notes: read these definitions as a register map vocabulary. For any field, the pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; extraction is generally `(value & MASK) >> SHIFT`, and composition is `(field << SHIFT) & MASK`. The visible chunk is especially useful for studying AMD shader instruction encoding layouts, image/buffer descriptor bit packing, SQC/SQ EDC fault reporting, and SPI wave/debug accounting.

### Chunk 3: `chunk-d1159d815f9f-00003-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

Partial header chunk defining C preprocessor bitfield metadata for AMD GC 9.4.3 shader/GPU registers. The visible content is almost entirely `#define` constants of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, used to pack, unpack, or test fields in 32-bit hardware register values.

Important visible register groups:

- SPI counters/debug/trap-screen fields: `SPI_CSQ_WF_ACTIVE_COUNT_*`, `SPI_LB_DATA_*`, `SPI_P[0-1]_TRAP_SCREEN_*`.
- `xcd0_gc_tpdec`: texture/data path control and status fields, including `TD_CNTL`, `TD_STATUS`, `TD_POWER_CNTL`, TD/TA EDC status, DSM/error-injection controls, and `TA_CNTL`, `TA_STATUS`.
- `xcd0_gc_gdsdec`: GDS configuration, busy/status bits, protection fault reporting, EDC counters/status, DSM controls, and watchdog fields.
- `xcd0_gc_rbdec`: depth/color backend controls such as `DB_DEBUG*`, cache/watermark/FIFO controls, `GB_ADDR_CONFIG`, backend redundancy/disable registers, tile/macrotile mode definitions, and CB hardware control/arbitration/DCC controls.
- `xcd0_gc_ea_gceadec`: graphics client/EA arbitration and priority mapping for DRAM and IO read/write paths, including client-to-group maps, group-to-VC maps, lazy accumulation, CAM depth/reorder limits, burst limits, priority aging/queuing/fixed/urgency, and quantization thresholds.

Dependencies are implicit: this header provides constants consumed by AMDGPU kernel driver code and related register access helpers. It contains no functions, types, includes, or runtime logic in the visible chunk. Its correctness depends on matching the corresponding hardware register address header and AMD GC 9.4.3 register specification.

Integration role: these masks/shifts are ABI-adjacent hardware interface definitions. Driver code can use them with register read/write macros to configure GPU blocks, decode fault/status registers, apply workarounds, tune cache/FIFO behavior, or report EDC/protection errors. The repeated `GB_TILE_MODE0` through `GB_TILE_MODE31` and `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15` definitions expose table-like hardware register layouts with identical fields per entry.

Risks:

- Any incorrect mask/shift can silently program the wrong hardware bits, causing rendering faults, hangs, broken power behavior, bad error reporting, or memory/tile-layout corruption.
- Several fields are control/debug/workaround oriented, for example `*_CHICKEN*`, `DISABLE_*`, `FORCE_*`, DSM/error injection, and cache arbitration knobs; casual changes are high risk.
- The chunk starts mid-token with `IVE_COUNT_6__COUNT__SHIFT`, so this is not a standalone file view and earlier context such as header guards or preceding SPI definitions is unavailable.
- Masks use `L` suffix constants; consumers should avoid signed-width surprises and use the project’s established register-field macros rather than open-coded arithmetic.

Study notes: read this as generated register-schema data, not hand-written behavior. The useful pattern is `value = (reg & FIELD_MASK) >> FIELD_SHIFT`, or writing by clearing `FIELD_MASK` and OR-ing a shifted field value masked into position. Pay special attention to address block comments; they organize symbols by GPU sub-block and make it easier to map a register name to the hardware unit being configured.

### Chunk 4: `chunk-d1159d815f9f-00004-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 9.4.3 hardware. It defines `#define` constants for register field shifts and masks, using the convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The file is data-only C preprocessor configuration: no functions, types, control flow, or runtime logic are visible.

Important visible register groups include:

- `GCEA_*`: GC EA arbitration, SDP credits/reserves, priority/urgency/quantum controls, latency sampling, perf counters, MAM controls, ECC/DSM/error-injection status, probe mapping, and SDP enable/power gating controls.
- `RMI_*`: RMI general controls/status, XBAR and demux arbitration, UTCL1 controls, scoreboard state, XNACK/debug/status, clock control, and spare registers.
- `ATC_L2_*`: ATC L2 translation/cache controls, cache data access fields, clock/power controls, DSM/ECC controls, CE/UE error status.
- `VM_L2_*`, `VML2_*`, `UTCL2_*`: VM L2 cache, invalidation, protection fault controls/status/address reporting, identity aperture registers, parity/ECC controls, and error status fields.

Dependencies are implicit: this header is meant to be included by AMDGPU kernel driver code that reads/writes MMIO registers and composes bitfields. It depends on companion register address headers or generated register access helpers not shown here. The constants are ABI/hardware-interface relevant because mask/shift values encode exact register layout.

Integration role: driver code can use these macros to set or extract fields, for example by shifting a value by `*_SHIFT` and masking with `*_MASK`. The visible `addressBlock` comments partition fields by hardware decode block, including `xcd0_gc_ea_gceadec2`, `xcd0_gc_ea_pwrdec`, `xcd0_gc_rmi_rmidec`, `xcd0_gc_utcl2_atcl2dec`, and `xcd0_gc_utcl2_vml2pfdec`.

Risks and gotchas:

- This is a partial chunk: it starts mid-definition and ends truncated at `UTCL2_CE_ERR_STA`, so include guards, generated provenance, full register coverage, and trailing definitions are unavailable.
- Several names contain repeated `MASK` tokens, such as `RMI_CLOCK_CNTRL__DYN_CLK_RB0_BUSY_MASK_MASK`; that appears to reflect field names ending in `_MASK`, not necessarily a typo.
- Many fields control fault behavior, cache invalidation, ECC injection, interrupt/crash policy, and request blocking. Incorrect use can cause hangs, missed faults, false fatal errors, or corrupted diagnostics.
- Masks use `L` suffix constants and include full-width values such as `0xFFFFFFFFL` and high-bit masks like `0x80000000L`; callers should use unsigned-width-safe operations when combining or shifting.

Study notes: read this as a hardware map, not as hand-authored logic. The repeated layout patterns are useful: groups of 4 or 8 virtual channels, read/write symmetry, low/high error status pairs, and CE/UE variants. For deeper understanding, pair these masks with the matching register offset header and call sites that write `VM_L2_*`, `ATC_L2_*`, `RMI_*`, or `GCEA_*` registers.

### Chunk 5: `chunk-d1159d815f9f-00005-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

This chunk is a generated AMD GPU register bitfield mask header for GC 9.4.3 hardware. It contains only preprocessor constants: `*_SHIFT` bit offsets and `*_MASK` bit masks for memory-management, VM invalidation, cache/TLB, and EDC/ECC-related registers. There is no executable logic in this view.

Important symbol groups visible here:

- `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`: identical per-VMID control fields for enabling contexts, page-table depth/block size, retry behavior, and fault interrupt/default behavior for range, dummy page, PDE0, valid, read, write, execute, and secure faults.
- `VM_CONTEXTS_DISABLE`: one disable bit per VM context 0-15.
- `VM_INVALIDATE_ENG0_*` through `VM_INVALIDATE_ENG17_*`: per-invalidation-engine semaphore, request, acknowledge, and address-range fields. Request fields include per-VMID invalidation mask, flush type, L2 PTE/PDE invalidation controls, L1 PTE invalidation, fault-status-address clearing, and request logging.
- `VM_CONTEXT*_PAGE_TABLE_BASE_ADDR_*`, `START_ADDR_*`, `END_ADDR_*`: per-context page-table base and virtual page range split into low/high registers.
- `MC_VM_*`: memory-controller VM aperture, framebuffer, DRAM, HBM, XGMI LFB, host mapping, PCI/MMIO, and steering fields.
- `L2TLB_TLB0_STATUS` and `UTC_GPUVA_VMID_TRANSLATION_ASSIST_*`: L2 TLB status plus translation-assist request/response fields including address, VMID, VFID, permissions, fragment size, memory type, ACK/NACK, and request bit.
- `TCP_*`, `TCI_*`, `TCC_*`, `TC_CFG_*`: texture/cache pipeline control and status fields, cache channel steering, address hashing, L1/L2 load/store/atomic policy registers, volatile policy bits, and EDC error-reporting registers.
- `*_UE_EDC_*` and `*_CE_EDC_*`: uncorrectable/correctable error status fields for TCP/TCI, including ECC/parity flags, valid bits, error info, counts, poison, address, and memory ID.

Dependencies are purely textual: consumers must include this header and use the macros with matching register address definitions from adjacent generated AMD ASIC headers. These masks are ABI/hardware-interface relevant because incorrect constants would program or decode the wrong MMIO bits.

Integration role: this file lets AMDGPU driver code build register values and extract fields without hard-coding numeric bit positions. It is especially relevant to VM setup, page-table invalidation, fault handling, cache/TLB configuration, and hardware error reporting.

Risks and caveats:

- The chunk begins mid-definition (`...TUS_HI__ERR_INFO_MASK`) and ends mid-`TCC_CTRL2`; the full file context is unavailable.
- Repeated per-context/per-engine definitions are easy to mistype if edited manually; this looks generated and should generally be regenerated from source register specs.
- Several fields are security/stability sensitive: VM fault defaults, secure protection fault bits, invalidation acknowledgements, and page-table address masks.
- `L`-suffixed masks should be used with appropriately sized unsigned values to avoid sign/width surprises in expressions.

Study notes: read this as a hardware register schema, not normal C logic. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; pairing those with register address macros elsewhere gives the complete MMIO programming model.

### Chunk 6: `chunk-d1159d815f9f-00006-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for the GC 9.4.3 graphics block. It contains only C preprocessor constants: `*_SHIFT` values and corresponding `*_MASK` values for hardware registers. The visible portion spans cache/TCC/TCA/TCX controls, shader program resource registers, compute dispatch/resource registers, and command processor registers.

Important symbol groups:

- `TCC_*`, `TCA_*`, `TCX_*`: cache/client fabric control, DSM/error injection controls, foreground clock-gating disable bits, soft reset, writeback/invalidate status, and correctable/uncorrectable error status fields.
- `SPI_SHADER_*`: graphics shader stage programming fields for PS/VS/GS/HS/LS/ES, including program address low/high, resource registers, user data slots `0..31`, CU enable masks, wave limits, SGPR/VGPR counts, LDS sizing, trap/debug/IEEE/FP16 flags.
- `COMPUTE_*`: compute dispatch setup and execution state, including dimensions, starts/restarts, thread counts, program address, dispatch packet/scratch address, `COMPUTE_PGM_RSRC1/2/3`, VMID, resource limits, static CU masks per SE, temporary ring size, relaunch/wave restore, and user data slots.
- `CP_*`, `CPC_*`, `CPG_*`, `CPF_*`: command processor and ring-buffer programming fields: ring base/control/read/write pointers, doorbell ranges, interrupt enable/status bits, UTCL1 controls/errors, ECC/fatal error reporting, pipe/ring priorities, debug and power/memory-sleep controls.

Dependencies are implicit: this header is meant to be included by AMDGPU kernel driver code that already knows register addresses and uses these masks/shifts to compose or decode 32-bit MMIO register values. The chunk itself declares no functions, structs, includes, or compile-time conditionals.

Integration role: this file is ABI/binary-tooling relevant because constants encode the hardware register layout. Driver register writes, interrupt handling, shader dispatch setup, error reporting, and GPU initialization may depend on exact bit positions. The `addressBlock` comments mark visible register namespaces such as `xcd0_gc_shdec` and `xcd0_gc_cppdec`.

Risks:

- Any incorrect mask/shift pair can silently program the wrong hardware bitfield.
- Many fields are full-width `0xFFFFFFFFL`; users must still respect the intended register semantics.
- High-bit masks use `L` suffix, so type width/sign behavior can matter in expressions on unusual compilation targets.
- This chunk starts mid-definition and ends truncated at `CP_ME1_PIPE1_INT_CNTL__CP_E`, so the full file is required before drawing completeness conclusions.

Study notes: treat this as generated hardware metadata, not hand-authored logic. When reading AMDGPU code that uses these symbols, pair each `*_MASK` with its matching `*_SHIFT`; do not assume similar-looking graphics, compute, and ring registers have identical bit layouts, because several stage-specific resource registers place related fields at different offsets.

### Chunk 7: `chunk-d1159d815f9f-00007-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

Partial header chunk defining register bitfield `__SHIFT` and `_MASK` macros for AMD GC 9.4.3 graphics/compute hardware blocks. The visible content is data-only C preprocessor metadata: no functions, structs, includes, or executable logic. It starts mid-definition and ends mid-`TCP_UTCL1_CNTL2` field, so surrounding guards and earlier/later register definitions are not visible.

Important symbol groups:

- CP interrupt control/status for `CP_ME1_PIPE{0..3}`, `CP_ME2_PIPE{0..3}`, and `CPC_INT_*`: fields for query status, dequeue request, ECC, SUA violation, GPF, WRM timeout, privileged register, opcode error, timestamp, reserved-bit error, and generic interrupts. The same bit layout repeats across ME/pipe variants.
- CP queue/context controls: priority counters, pipe priorities, program counter starts, interrupt routine starts, context limits, IQ wait timers, VMID reset/preempt/status, PQ/RB status, CPC instruction cache base/control, MQD controls, doorbell controls, soft reset, and scheduler queue selection.
- CP ECC/EDC/error reporting: `*_UE_ERR_STATUS_*`, `*_CE_ERR_STATUS_*`, `CP_MEC*_F32_INT_DIS`, DSM/error-injection controls, and fatal uncorrectable error masks/flags.
- SPI scheduling/debug/resource controls: arbitration priorities/cycles, shader-stage debug enables, wave trap/stall controls, scratch address status, compute queue reset, per-CU resource reservation and enable masks, and compute wavefront context-save control.
- HQD/MQD queue descriptors: active/VMID/persistent state, queue and pipe priority, PQ/IB/EOP base addresses and pointers, doorbell control, dequeue/offload/semaphore/message controls, AQL dispatch/control, context-save state, GDS resource state, and HQD error bits.
- TCP/UTCL1/watchpoint controls: four TCP watch address/control slots, GATCL1 invalidation/force-miss/cache reduction controls, DSM controls, clock-gating controls, and partial UTCL1 control definitions.

Dependencies and integration role:

- These macros are intended to be consumed by AMDGPU kernel driver code that reads, writes, masks, or composes memory-mapped GPU register values.
- Register address names are not visible in this chunk; this file supplies field-level masks/shifts and likely pairs with generated register-offset headers for the same ASIC block.
- `addressBlock` comments segment generated definitions by hardware decode blocks such as `xcd0_gc_cppdec2`, `xcd0_gc_spipdec`, `xcd0_gc_cpphqddec`, and `xcd0_gc_tcpdec`.

Risks:

- High repetition means copy/generated consistency matters: a wrong bit position or mask silently corrupts hardware programming.
- Some mask names duplicate semantic suffixes, e.g. `CP_EDC_FUE_CNTL__CP_FUE_MASK_MASK`, because field name includes `MASK`; users must distinguish field names from macro suffixes.
- Several masks use full-width or high-bit constants with `L`; consumers should use unsigned-width-safe operations when combining values.
- The chunk is partial, so do not assume include guards, register addresses, or all fields for `TCP_UTCL1_CNTL2` are present from this view.

Study notes:

- Treat this as generated ABI/hardware contract data, not handwritten driver behavior.
- For any register write, pair a field’s `__SHIFT` with its `_MASK`; clear the mask before OR-ing shifted values.
- Repeated layouts across ME pipes and error-status blocks are useful for table-driven code, but this header exposes only flat preprocessor symbols.

### Chunk 8: `chunk-d1159d815f9f-00008-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 9.4.3 shader/graphics blocks. It contains only preprocessor constants: each register field is represented by a `__SHIFT` value and a matching `_MASK` value, intended for packing/unpacking 32-bit hardware register values.

Important visible register groups:

- `TCP_*`: texture cache / UTCL1 status and control fields, including fault/retry/PRT/timeout status bits, DSM error injection controls, and perf counter filters.
- `GDS_*`: Global Data Share configuration for VMID-indexed base/size, GWS resource assignment/reset, ordered append masks, context switch counters, clock/power-gating-related enhancement bits, and compute wave ID limit.
- `RAS_*`: reliability/availability/serviceability signature control, mask, and signature registers for several graphics sub-blocks.
- `DB_*`: depth buffer render control, count control, depth/stencil view/info/base/clear registers, override controls, DFSM control, and stencil operations.
- `PA_SC_*` / `PA_CL_*` / `PA_SU_*`: scan converter, viewport scissor/Z range, raster config, clip rects, edge rules, viewport transforms, user clip planes, and screen offsets.
- `CB_*`: color buffer target/shader masks, blend constants, and DCC control.
- `CP_*`: command processor context fields for perfmon, pipe ID, ring ID, and VMID.
- `SPI_PS_INPUT_CNTL_N`: repeated pixel shader input control definitions for inputs `0` through at least `19`, with fields for offset, default values, interpolation flags, point-sprite handling, duplication, FP16 interpolation, and attribute validity.

Dependencies are implicit rather than expressed here: consumers need the corresponding register address header and standard C preprocessor inclusion. This file does not define helper functions or types; it supplies ABI-sensitive numeric constants used by AMDGPU driver code when programming hardware registers.

Integration role: this header is part of the low-level DRM AMD register definition surface. Driver code can combine masks and shifts to construct register writes, decode register reads, initialize GPU state, configure graphics pipeline state, collect performance counters, or handle error/status reporting for this ASIC generation.

Risks:

- Values are hardware-contract constants; incorrect masks or shifts would directly misprogram registers.
- Many repeated VMID, viewport, and shader-input definitions are mechanically similar, so copy/generation errors are hard to spot by eye.
- Some masks cover full 32-bit values with `0xFFFFFFFFL`; signedness/width assumptions matter when used in expressions.
- The chunk begins and ends mid-file, so include guards, address definitions, generation metadata, and later fields are not visible.
- Fields named `UNUSED` still have masks; consumers should avoid treating them as writable semantics without hardware documentation.

Study notes:

- The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `__SHIFT` gives the bit offset; `_MASK` gives the already-positioned bit mask.
- Repeated numbered blocks indicate array-like hardware register banks, but this header exposes them as individual macros.
- This file is data-like source: correctness is about matching the ASIC register specification, not algorithmic behavior.

### Chunk 9: `chunk-d1159d815f9f-00009-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

**Purpose:** Partial generated register bitfield mask/shift header for AMD GC 9.4.3 graphics hardware. This chunk defines C preprocessor constants for programming shader processor input, vertex/geometry/tessellation paths, rasterization, depth/stencil, color buffer, streamout, MSAA sample locations, and render-target color state registers.

**Important symbols/configuration:** The file uses a consistent naming convention: `REGISTER__FIELD__SHIFT` gives the bit offset and `REGISTER__FIELD_MASK` gives the masked bit range. Major visible register groups include `SPI_PS_INPUT_CNTL_20` through `_31`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, shader export format registers, `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, `DB_DEPTH_CONTROL`, `DB_SHADER_CONTROL`, clipping/raster state under `PA_*`, geometry/tessellation state under `VGT_*`, streamout state, MSAA sample-location registers, and color target state beginning with `CB_COLOR0_*` through partial `CB_COLOR3_*`.

**Dependencies:** This chunk has no includes, functions, types, or runtime dependencies visible. Its only “API” is macro constants consumed by AMDGPU driver code or generated register access helpers elsewhere. Constants use `L` suffix integer literals, so callers should treat them as register-width bit masks and combine them with normal C bit operations.

**Integration role:** These definitions are ABI/binary-tooling-relevant because they encode exact hardware register layouts. Driver code can construct MMIO or command-stream register values by shifting field values with `__SHIFT` and constraining them with `MASK`. Repeated register families such as `CB_BLENDn_CONTROL`, `CB_COLORn_*`, and `PA_SC_AA_SAMPLE_LOCS_*` expose per-render-target or per-sample-slot variants without loops or data tables.

**Risks:** Any typo in a shift or mask silently produces incorrect hardware programming. Several fields occupy high bits, including `0x80000000L`; code using signed 32-bit intermediates could get surprising signed values. Repeated generated blocks increase copy/paste risk, though the uniform pattern makes mechanical validation possible. Reserved fields are exposed for `VGT_GS_MODE`, so callers should avoid setting them unless required by hardware documentation.

**Study notes:** Read this as a hardware schema, not executable logic. The key learning pattern is mapping a register name to fields, then using `MASK`/`SHIFT` pairs to pack values. Especially relevant subsystems in this chunk are pixel shader interpolation inputs, blend/depth state, primitive assembly and geometry shader state, streamout buffers, MSAA layout, conservative rasterization, and render-target color metadata such as CMASK/FMASK/DCC base and control fields.

### Chunk 10: `chunk-d1159d815f9f-00010-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

Partial chunk of an AMD GPU register bitfield header for GC 9.4.3. The file defines C preprocessor macros for register field shifts and masks, using a consistent naming pattern:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Purpose: provide symbolic bit layout definitions for low-level AMDGPU register programming, especially for graphics command processor, color buffer, shader tracing, GDS, performance counters, and error-status registers. No functions, structs, includes, or executable logic are visible in this chunk.

Important visible areas:

- `CB_COLOR3` through `CB_COLOR7`: color buffer render target fields for base addresses, metadata bases, DCC control, CMASK/FMASK, view, format info, attributes, clear words, and compression controls.
- `CP_*`: command processor registers for EOP completion, fences, stream-out, primitive counters, pipe stats, scratch registers, DMA, coherent cache actions, indirect buffers, semaphores, append buffers, and draw/dispatch/index addresses.
- `CP_COHER_*` and `CP_ME_COHER_*`: cache coherency control/status definitions, including TC/CB/DB/SQ cache actions and base/size fields in 256-byte units.
- `SQ_THREAD_TRACE_*`: shader thread trace buffer control, masks, modes, status, write pointer, token masks, and userdata registers.
- `GDS_*`: Global Data Share read/write, atomic, GWS resource, and OA control fields.
- `GC_CANE_*`: CANE error status and correctable/uncorrectable error reporting fields, including ECC/parity flags, address-valid bits, memory ID, and counters.
- `*_PERFCOUNTER*_LO/HI` and `*_PERFCOUNTER*_SELECT`: performance counter data and selection fields for CP, GRBM, WD, IA, VGT, PA, SPI, SQ, SX, GDS, texture/cache blocks, CB/DB/RLC/RMI, ATC L2, VM L2, and L2 TLB.

Dependencies are implicit: consumers must pair these masks with the matching register address definitions elsewhere, likely another generated ASIC register header. The macros are intended for C code that composes MMIO register values via shifts, masks, and register read/modify/write helpers. This chunk itself has no direct dependency statements.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Values encode hardware-visible bit positions, register widths, address alignment requirements, and status/control semantics. Driver code using these macros must preserve exact numeric values; changing them changes how the kernel programs GPU hardware.

Risks:

- Many fields use full-width masks such as `0xFFFFFFFFL`; callers must ensure correct integer width and avoid sign/extension surprises when combining with wider types.
- Address fields often start at bit `0x2`, `0x3`, or `0x5`, indicating alignment requirements. Passing unaligned addresses would silently lose low bits when masked.
- Several `_HI` address fields expose only `0x0000FFFFL` or `0x000000FFL`, so address construction must match the hardware address-width convention.
- Repeated register families differ subtly. For example, some perf counter high registers are full 32-bit masks while `PA_SU_PERFCOUNTER*_HI` uses `0x0000FFFFL`.
- Some fields are marked `OBSOLETE`, `UNUSED`, `RESERVED`, or `HW_USE_ONLY`; driver code should avoid treating those as ordinary software-controlled fields.
- The visible chunk begins and ends mid-file, so header guards, generator provenance, register address companions, and any helper macros are not visible here.

Study notes:

- Read this as generated hardware metadata, not handwritten logic.
- The safest way to understand a field is to group by prefix: `CB_` color buffer, `CP_` command processor, `SQ_` shader queue/thread trace, `GDS_` global data share, `GC_CANE_` error handling, and `*_PERFCOUNTER*` performance monitoring.
- For register programming, masks define legal bit ranges; shifts define packing positions. Values should generally be masked before OR-ing into a register word.
- Address-like fields named `BASE_256B`, `COHER_SIZE_256B`, or similar imply units rather than raw bytes.

### Chunk 11: `chunk-d1159d815f9f-00011-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GFX/GC 9.4.3 hardware. It defines `#define` constants for register field shifts and masks, mainly performance counter, RLC, SPM, clock/power-gating, VM/L2/TLB, and SERDES control/status registers. There are no functions or types here; the file is consumed by driver C code that programs MMIO registers using these symbolic bit positions.

Important symbol families include `*_PERFCOUNTER*_SELECT`, `*_PERFCOUNTER*_CFG`, and `*_PERFCOUNTER_RSLT_CNTL` for selecting performance events, modes, counter ranges, start/stop triggers, enable/clear bits, and saturation behavior. Covered blocks include `GRBM`, `WD`, `IA`, `VGT`, `PA_SU`, `PA_SC`, `SPI`, `SQ`, `SX`, `GDS`, `TA`, `TD`, `TCP`, `TCC`, `TCA`, `CB`, `DB`, `RMI`, `ATC_L2`, `MC_VM_L2`, and `L2TLB`.

The RLC/SPM section is especially broad. It defines ring buffer setup fields such as `RLC_SPM_PERFMON_RING_BASE_LO/HI`, `RLC_SPM_PERFMON_RING_SIZE`, segment sizing, mux-select address/data fields, sample delays per block, interrupt control/status, memory control, and IOV perf counter access fields. RLC control/status fields cover safe mode handshakes, microcode flags, GPM timers, thread enable/reset/priority, load balancing, power gating, clock counting, SERDES read/write control, scratch/data registers, SRM command registers, and busy/status reporting.

Dependencies are implicit: users need the corresponding register address header and common AMDGPU bitfield helpers/macros to combine these masks with values. This file supplies only field layout, not register addresses, accessors, sequencing rules, or valid enumerated values.

Integration role is hardware ABI-like: these constants encode the exact GC 9.4.3 register contract expected by the kernel driver. Code that initializes power management, RLC firmware interaction, performance monitoring, profiling, virtualization counters, or debug/status paths can use these names instead of raw literals.

Risks are mostly correctness and hardware-safety risks. A wrong mask or shift can silently program the wrong register field, corrupt neighboring reserved bits, misconfigure counters, break power-gating flows, or cause unreliable performance data. Several registers expose reserved masks; writes should preserve reserved fields unless hardware documentation says otherwise. Similar-looking repeated blocks are not always identical, for example some counters use 6-, 7-, 8-, 9-, or 10-bit `PERF_SEL` fields, and `TCC/TCA *_SELECT1` place `PERF_MODE2` and `PERF_MODE3` differently than many other blocks.

Study notes: read this as a register schema, not executable logic. Track each macro as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Pay attention to repeated counter patterns: low fields usually hold event select values, high nibbles often hold `PERF_MODE`, and mid fields often hold `CNTR_MODE` or secondary event selects. For RLC/SPM, separate setup registers, live status registers, command registers, and data windows before reasoning about driver flows.

### Chunk 12: `chunk-d1159d815f9f-00012-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 9.4.3. It defines C preprocessor constants for register field shifts and masks, not executable logic. The visible region covers the tail of `RLC` register fields, then enters `addressBlock: xcd0_gc_pwrdec` with many `CGTS_*` power/clock-gating control register fields.

Important symbols include repeated `__SHIFT` and `_MASK` pairs such as `RLC_SRM_INDEX_CNTL_ADDR_[0-7]__ADDRESS`, `RLC_SRM_INDEX_CNTL_DATA_[0-7]__DATA`, `RLC_UTCL1_STATUS*`, `RLC_PREWALKER_UTCL1_*`, `RLC_DSM_*`, `RLC_UE_ERR_STATUS_*`, and `RLC_CE_ERR_STATUS_*`. These describe bit positions for RLC SRM indexing, SMU command arguments, UTCL1/UTCL2 status/control, prewalker trigger/address/size programming, semaphore/client IDs, interrupt flags, GPU clock counters, and correctable/uncorrectable error status reporting.

The `CGTS_*` section defines masks for graphics core power/clock control: `CGTS_SM_CTRL_REG`, `CGTS_RD_CTRL_REG`, TCC disable registers, and a large repeated matrix of per-CU block controls. The per-CU patterns cover `SP0`, `SP1`, `LDS_SQ`, `TA_SQC`, `TD_TCP`, and `TCPI` style registers for CUs 0 through at least 9 in the visible chunk, continuing through CU15 for most block types. Fields consistently include block value bits, override flags, busy override bits, light-sleep override bits, and SIMD-busy override bits.

Dependencies are implicit: consumers must include this header alongside the corresponding register-address header and AMD DRM register access helpers. The constants are meant to be used with MMIO/register read-modify-write code, where masks isolate fields and shifts encode/decode values. This file itself has no includes, types, functions, or runtime dependencies visible in the chunk.

Integration role is ABI/hardware-interface critical. These constants encode the exact bit layout expected by AMD GPU firmware/driver register programming for GC 9.4.3 hardware. Any mismatch affects low-level power management, RLC microcontroller control, memory translation fault handling, error injection/status paths, and compute-unit clock-gating behavior.

Risks are mostly mechanical but high impact: wrong masks or shifts can silently program reserved bits, target the wrong compute unit sub-block, mis-handle ECC/error status, or corrupt clock/power gating state. Repeated generated patterns are especially prone to copy/paste or generation errors; visible examples include many nearly identical `CGTS_CU<n>_*` definitions and truncated chunk ending mid-definition at `CGTS_CU9_TCPI_CTRL_REG__TCPI_BUSY_OVERRIDE_MASK`, so completeness cannot be assessed from this view.

Study notes: treat this as register metadata rather than driver policy. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; masks are 32-bit hex literals with `L` suffix. Reserved masks mark bits that should generally be preserved or avoided unless hardware documentation says otherwise. For understanding usage, search consumers of specific symbols such as `RLC_UTCL1_STATUS__FAULT_DETECTED_MASK`, `RLC_DSM_CNTL2__INJECT_DELAY_MASK`, or `CGTS_SM_CTRL_REG__MGCG_ENABLED_MASK` in driver code.

### Chunk 13: `chunk-d1159d815f9f-00013-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

Partial view of a generated AMD GPU GC 9.4.3 register bitfield mask header. It defines C preprocessor constants for register field shifts and masks, with no functions, types, includes, or executable logic visible. The closing `#endif` indicates the real file has an include guard outside this chunk.

**Purpose:** provide symbolic bit positions for MMIO/register programming in the AMD DRM driver. Consumers can compose, extract, and preserve fields using `*_SHIFT` and `*_MASK` macros.

**Important symbols/configuration:**
- `CGTS_CU10_TCPI_CTRL_REG` through `CGTS_CU15_TCPI_CTRL_REG`: per-CU TCPI override/busy/LS/SIMD-busy fields.
- Many `CGTT_*_CLK_CTRL`, `*_CGTT_SCLK_CTRL`, `SQ_*_CLK_CTRL`, `TD_CGTT_CTRL`, `TA_CGTT_CTRL`: clock-gating delay, hysteresis, stall override, soft override, debug, perf, and register/core override fields.
- `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`: force-CU-on masks split by shader half, `SH0` low 16 bits and `SH1` high 16 bits.
- `SQ_POWER_THROTTLE`, `SQ_POWER_THROTTLE2`: shader power throttle limits, interval sizing, phase offset, and reference-clock selection.
- `xcd0_gc_hypdec` block: CP/RLC hypervisor and microcode access registers, including PFP/ME/CE/MEC microcode address/data/checksum fields.
- GPU virtualization / SR-IOV fields: `RLC_GPU_IOV_*`, VF enable/mask/doorbell/status/reset/scheduler/int registers, SDMA0-7 preempt/save/restore/busy status.
- `xcd0_gc_utcl2_vmsharedhvdec` block: VF0-15 framebuffer size/offset, IOMMU enable/perf, PCIe ATS enable, MARC base/reloc/len split low/high, XGMI GPUIOV enable bits.
- `xcd0_gc_pspdec` block: PSP-facing debug/security/remap/error registers such as `CPG_PSP_DEBUG`, `CPC_PSP_DEBUG`, `GRBM_SEC_CNTL`, `GRBM_IOV_ERROR_FIFO_DATA`, `RLC_FWL_FIRST_VIOL_ADDR`.
- `sqind` block: shader queue indirect debug/wave state registers, including `SQ_WAVE_MODE`, `SQ_WAVE_STATUS`, `SQ_WAVE_TRAPSTS`, `SQ_WAVE_HW_ID`, GPR/LDS allocation, PC/inst/debug/TTMP/EXEC, and SQ interrupt word layouts.

**Dependencies/integration role:** this header depends only on the C preprocessor. It is likely paired with address/register offset headers; this file supplies field layout only. It is ABI/binary-tooling relevant because these constants encode hardware-visible register layouts used by kernel driver MMIO programming, firmware loading, virtualization control, debugging, and wave-state inspection.

**Risks:** edits are high risk because wrong masks or shifts can write reserved bits, corrupt firmware/microcode loading, break clock-gating behavior, or mis-handle VF/PF isolation. Many fields are repetitive across VF, SDMA, CU, and clock-control instances, so copy/paste drift is a realistic maintenance hazard. Reserved masks should be preserved and not casually written.

**Study notes:** macros use `L`-suffixed hex constants and mostly describe 32-bit register fields. Repeated low/high address patterns, VF0-15 arrays, and SDMA0-7 status blocks are useful landmarks. For register writes, study both the mask and shift together; for full-width `0xFFFFFFFFL` data fields, no packing is needed beyond 32-bit value handling.

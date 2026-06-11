# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h/chunk-70d868563571-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h/chunk-70d868563571-00002-of-00003_research.md` |
| 3 | 524288-538320 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h/chunk-70d868563571-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-70d868563571-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h`

**Purpose**  
Partial view of a generated-looking ASIC defaults header for AMD GC IP `10_1_0`. It defines reset/default values for hundreds of memory-mapped registers as preprocessor macros of the form `mm<REGISTER>_DEFAULT`. There is no executable code here: this is a compile-time data source for low-level driver code.

**Important symbols/configuration**  
The file is guarded by `_gc_10_1_0_DEFAULT_HEADER`. Content is organized by `// addressBlock:` comments, which act as the main index into hardware sub-blocks. Visible blocks include:
- `gc_sdma0_sdma0dec`, `gc_sdma1_sdma1dec`: SDMA engine defaults, including ring-buffer, IB, doorbell, AQL, UTCL1, perf counter, and preemption-related registers. Repeated patterns across `GFX`, `PAGE`, and `RLC0..RLC7` queues suggest per-engine/per-queue default state tables.
- `gc_grbmdec`: GRBM global graphics block control/status defaults.
- `gc_cpdec`, `gc_cppdec`, `gc_cpphqddec`: command processor defaults for MEC/ME/PFP/CE/HQD queues, ring control, VMID, interrupt, dequeue, context save, and doorbell programming.
- `gc_padec`, `gc_sqdec`, `gc_shsdec`, `gc_shdec`, `gc_spipdec`, `gc_spipdec2`: front-end, shader, SPI/SQ, and compute/pipeline register defaults, including shader program resource registers and compute dispatch state.
- `gc_rbdec`, `gc_tcdec`, `gc_tcpdec`, `gc_tpdec`: render backend, texture cache/path, and texture processor defaults.
- `gc_gcvml2pfdec`, `gc_gcvml2vcdec`, `gc_gcvmsharedpfdec`, `gc_gcvmsharedvcdec`, `gc_utcl1dec`, `gc_gcatcl2dec`: VM, ATC, UTCL, invalidate engine, page-table, and aperture defaults.
- `gc_gceadec`, `gc_gceadec2`, `gc_gceadec3`, `gc_rmi_rmidec`, `gc_pmmdec`: memory fabric / address decode / RMI / global cache related defaults.
- `gc_gdspdec`, `gc_gdsdec`: GDS partitioning, VMID sizing, GWS/OA allocation.
- `gc_gfxdec0`: graphics-context state defaults; this chunk ends mid-block.

Notable patterns visible in the values:
- Most address/base/program/user-data registers default to `0x00000000`, reinforcing that this is reset-state metadata.
- Some nonzero defaults encode architectural policy and bring-up assumptions, e.g. `mmSDMA0/1_CNTL_DEFAULT`, `mmCP_ME_CNTL_DEFAULT`, `mmSQ_CONFIG_DEFAULT`, `mmGB_ADDR_CONFIG_DEFAULT`, `mmGCVM_L2_CNTL_DEFAULT`, `mmCP_HQD_PQ_CONTROL_DEFAULT`.
- Paired `*_DEFAULT` definitions across SDMA0 and SDMA1 are nearly mirrored, with small differences such as `mmSDMA0_STATUS2_REG_DEFAULT` vs `mmSDMA1_STATUS2_REG_DEFAULT`.

**Dependencies**  
This header depends only on the C preprocessor. Semantically, it depends on matching register-name conventions used elsewhere in the AMD GPU driver stack. The macros are meaningful only when paired with corresponding register address/field definitions from sibling ASIC register headers and with code that knows how to program/read these MMIO registers.

**Integration role**  
This file is part of the ASIC-description layer under `drivers/gpu/drm/amd/include/asic_reg/gc/`. Its role is to centralize per-register reset/default values for GC 10.1.0 so driver code can compare against hardware defaults, initialize tables, or emit generation-specific register programming without hardcoding literals inline.

**Risks / maintenance concerns**  
- High brittleness: the file is enormous and macro-only, so manual edits are error-prone.
- Weak readability: repeated near-identical sequences across engines/queues make copy/paste mistakes hard to spot.
- ABI/hardware sensitivity: a single incorrect literal can silently misprogram hardware state.
- Chunk is incomplete: `gc_gfxdec0` is truncated here, so conclusions should be limited to visible address blocks.
- No semantic typing: all data is raw hex, so bit meaning must be resolved from separate register-field headers or hardware docs.

**Study notes**  
- Read by address block, not linearly; each block maps to a hardware IP area.
- Treat this as reference data, not logic. The interesting questions are where these defaults are consumed and which registers diverge from zero.
- For follow-up study, correlate a few anchor macros like `mmGB_ADDR_CONFIG_DEFAULT`, `mmGCVM_L2_CNTL_DEFAULT`, `mmCP_RB_CNTL_DEFAULT`, and `mmSDMA0_GFX_RB_CNTL_DEFAULT` with their field-definition headers and the GC 10.1.0 init code.

### Chunk 2: `chunk-70d868563571-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h`

Partial chunk of an auto-generated AMD GC 10.1.0 register-default header. It contains only `#define` constants mapping GPU register/default-symbol names to reset/default hex values; no functions, types, includes, or visible include guards in this chunk.

Important visible symbol groups are organized by `// addressBlock:` comments. The first large group covers graphics pipeline defaults: viewport/scissor/depth ranges, PA/SC/CL state, SPI pixel shader inputs, SX/CB/DB state, VGT/GE draw and tessellation state, streamout, color buffer slots `CB_COLOR0..7`, and associated base/ext/DCC/CMASK/FMASK defaults. Most are `0x00000000`, with notable nonzero defaults such as `mmPA_SC_MODE_CNTL_1_DEFAULT 0x06000000`, `mmIA_MULTI_VGT_PARAM_DEFAULT 0x000000ff`, `mmIA_MULTI_VGT_PARAM_PIPED_DEFAULT 0x006000ff`, screen extents min/max pairs `0x7fff7fff` / `0x80008000`, and `mmVGT_TF_RING_SIZE_UMD_DEFAULT 0x0000c000`.

Later blocks define command processor and micro-engine defaults: `gc_gfxudec` includes EOP fence addresses/data, streamout counters, scratch registers, CP DMA/coherency registers, indirect buffer bases/sizes, draw/dispatch/index bases, and GDS atomics. Nonzero defaults include `mmCP_COHER_START_DELAY_DEFAULT 0x00000020`, `mmCP_DMA_CNTL_DEFAULT 0x00100020`, `mmGRBM_GFX_INDEX_DEFAULT 0xe0000000`, and `mmGDS_ATOM_COMPLETE_DEFAULT 0x00000001`. `gc_cprs64dec` contains MES/RISC-style control/status registers, program counter defaults, priority/quantum fields, GP registers, and debug trigger state; nonzero values include `mmCP_MES_PRGRM_CNTR_START_DEFAULT 0x00000800`, `mmCP_MES_CNTL_DEFAULT 0x40000000`, and pipe priorities.

Cache, memory, QoS, performance, RLC, power, hypervisor, SDMA, VM, CAC, SPM, and SQ indexed register defaults are also present. Examples include `mmGL2C_CTRL_DEFAULT 0xf35fff7f`, `mmGL2C_CTRL2_DEFAULT 0x1402002f`, GUS arbitration/priority constants, many `*_PERFCOUNTER*_LO/HI_DEFAULT` zeroed counter values, `*_SELECT_DEFAULT` event-selector masks like `0x000fffff`, RLC power-gating and scheduler defaults, CGTT clock-control defaults, virtual-function/IOMMU defaults for up to VF31, and indexed `ixGC_CAC_*`, `ixGLB_*_SAMPLEDELAY_DEFAULT`, `ixSE_*_SAMPLEDELAY_DEFAULT`, and `ixSQ_WAVE_*_DEFAULT` symbols.

Dependencies are implicit rather than direct: users of this header need matching register-address and bitfield headers for GC 10.1.0 to pair each `*_DEFAULT` value with an actual register offset and field layout. The macro naming suggests integration with AMDGPU register initialization, reset-state validation, debug dumps, power/performance setup, and generated register tooling.

Risks: the file is data-heavy and generated-looking, so manual edits are high risk. A wrong literal can silently alter hardware bring-up, clock/power behavior, virtualization state, or perf-counter programming. The visible `mmRLC_CGTT_MGCG_OVERRIDE_DEFAULT 0x10000ffff` is wider than 32 bits, which may be intentional but is worth checking against consumers that assume 32-bit register defaults. The chunk ends mid-definition at `ixSQ_WAVE_TTMP10_DEFAULT`, so this excerpt is incomplete and should not be parsed standalone.

Study notes: read this beside the corresponding `gc_10_1_0_offset.h` and mask/shift headers. Treat `mm*` and `ix*` namespaces as different access paths, and use the `addressBlock` comments to understand which hardware block owns each default. Most values are reset zeros; the nonzero constants are the useful landmarks for initialization policy and hardware-specific behavior.

### Chunk 3: `chunk-70d868563571-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h`

Partial header chunk defining default register values for AMD GPU GC 10.1.0 ASIC register blocks. The visible code is entirely preprocessor constants and ends the header with `#endif`.

Purpose:
- Provides `_DEFAULT` values for hardware registers, likely consumed by AMD DRM/GPU initialization, reset, debug, or register-description code.
- The visible region covers shader wave scratch/execution defaults and the `didtind` address block defaults.

Important symbols/configuration:
- `ixSQ_WAVE_TTMP11_DEFAULT` through `ixSQ_WAVE_TTMP15_DEFAULT`: temporary wave registers default to `0x00000000`.
- `ixSQ_WAVE_M0_DEFAULT`, `ixSQ_WAVE_EXEC_LO_DEFAULT`, `ixSQ_WAVE_EXEC_HI_DEFAULT`: wave execution-related defaults, all zero.
- `ixSQ_WAVE_FLAT_SCRATCH_*_DEFAULT` and `ixSQ_WAVE_FLAT_XNACK_MASK_DEFAULT`: flat scratch/XNACK defaults, all zero.
- `ixSQ_INTERRUPT_WORD_*_DEFAULT`: interrupt word defaults, all zero.
- `ixDIDT_*_DEFAULT`: DIDT control/stall/throttle/EDC defaults for `SQ`, `DB`, `TD`, and `TCP` blocks.
- Repeated DIDT defaults include:
  - `CTRL0`: `0x0000ff00`
  - `CTRL1`: `0x00ff00ff`
  - `CTRL2`: `0x18800004`
  - `STALL_CTRL`: `0x00fff000`
  - `TUNING_CTRL`: `0x00010004`
  - `STALL_AUTO_RELEASE_CTRL`: `0x00ffffff`
  - `CTRL3`: `0x00038000`
  - stall patterns: `0x01010001`, `0x11110421`, `0x25291249`, `0x00002aaa`
  - `EDC_CTRL`: `0x00001c00`
  - `EDC_TIMER_PERIOD`: `0x00003fff`
- `ixDIDT_TCP_CTRL_OCP_DEFAULT` differs from `SQ`, `DB`, and `TD`: TCP uses `0x0000ffff`; the others shown use `0x000000ff`.

Dependencies:
- No includes, functions, types, or expressions are visible in this chunk.
- These macros depend on consumers knowing matching register names and bit layouts from other generated ASIC headers.

Integration role:
- Acts as a register-default database for GC 10.1.0 hardware.
- The uniform naming convention enables mechanical use by register tables, initialization paths, diagnostics, or generated tooling.

Risks:
- Values are raw hex literals with no bitfield explanation in this chunk; incorrect edits would be hard to review without matching register specs.
- The chunk begins with a dangling `0x00000000`, indicating the first visible line is cut from a preceding macro definition.
- Large repeated macro families create copy/paste risk; the TCP `CTRL_OCP` exception is easy to miss.
- No compile-time validation is visible here; correctness depends on generated source accuracy or external hardware documentation.

Study notes:
- Treat this as data, not logic.
- Compare related blocks by suffix: `SQ`, `DB`, `TD`, and `TCP` mostly share the same DIDT defaults.
- Pay special attention to non-uniform values such as `ixDIDT_TCP_CTRL_OCP_DEFAULT`.
- Do not infer bit meanings from names alone; pair these defaults with register-offset and mask/shift headers when studying behavior.

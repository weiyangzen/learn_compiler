# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h/chunk-7af5a8afead2-00001-of-00002_research.md` |
| 2 | 262144-344221 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h/chunk-7af5a8afead2-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7af5a8afead2-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h`

**Purpose:**  
This is an AMDGPU ASIC register-default header for the GFX Core 9.0 block. It defines reset/default values for many GC hardware registers as C preprocessor macros named `mm<REGISTER>_DEFAULT`. The visible chunk is data-only: no functions, structs, enums, or executable logic.

**Important Symbols / Configuration:**  
The file is protected by `_gc_9_0_DEFAULT_HEADER`. Register defaults are grouped by `// addressBlock:` comments, including `gc_grbmdec`, `gc_cpdec`, `gc_padec`, `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, `gc_rbdec`, VM/UTCL2 blocks, shader/compute blocks, CP queue/HQD blocks, RAS, graphics context registers, and performance counter blocks. Most defaults are `0x00000000`, but nonzero values encode hardware reset policy, queue sizing, masks, cache/VM behavior, shader masks, doorbell ranges, perf-counter select defaults, and graphics pipeline state.

**Dependencies:**  
The visible code has no includes and depends only on the C preprocessor. Consumers likely pair these names with companion GC 9.0 register offset and mask/shift headers, but that relationship is not shown in this chunk.

**Integration Role:**  
This header is intended to be included by AMDGPU driver code that needs canonical default values for GC 9.0 registers, such as initialization, reset, diagnostics, register dumps, or generated tables. The address-block comments preserve hardware-register grouping, which helps align the macros with ASIC register database output.

**Risks:**  
These constants are ABI/binary-tooling-relevant because wrong defaults can misprogram GPU hardware. Risks include stale generated values, copy/paste mismatch between register name and value, accidental macro redefinition, and consumers assuming that `0` means safe to write when some registers may be read-only/status-like. Since this is chunk 1 of 2, the file may continue with more defaults and the final `#endif` is not visible here.

**Study Notes:**  
Treat this as generated hardware metadata rather than hand-authored logic. Study it by block: GRBM for graphics register bus/status, CP/CPC/CPF/MEC/HQD for command processor queues, SQ/SPI/SX for shader execution, PA/VGT/DB/CB for graphics pipeline state, VM/UTCL2/MC for address translation, TCP/TCC/TCA/RMI for cache/memory path, GDS for global data share, RAS/EDC for reliability counters, and PERF blocks for performance monitoring defaults.

### Chunk 2: `chunk-7af5a8afead2-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h`

**Purpose:** Partial view of a C preprocessor header defining default reset/configuration values for AMD GC 9.0 GPU registers. The visible content is entirely `#define` constants with `_DEFAULT` suffix, grouped by `// addressBlock:` comments.

**Important symbols/configuration:** The chunk covers defaults for RLC/SPM performance monitoring, ATC/VM L2 perf counters, RLC control/power-gating state, graphics power/clock gating, UTCL2/VM shared virtualization registers, hypervisor/IOV registers, CAC accounting/weight registers, SQ wave debug registers, and DIDT throttling/stall controls. Notable nonzero defaults include `mmRLC_CNTL_DEFAULT 0x00000001`, `mmRLC_MEM_SLP_CNTL_DEFAULT 0x00020200`, `mmRLC_CGTT_MGCG_OVERRIDE_DEFAULT 0xffffffff`, `mmCGTS_SM_CTRL_REG_DEFAULT 0x00600200`, many `mmCGTT_*_CLK_CTRL_DEFAULT 0x00000100`, `ixGC_CAC_CNTL_DEFAULT 0x000001fe`, and repeated DIDT defaults such as `0x0000ff00`, `0x00ff00ff`, and `0x18800004`.

**Dependencies:** No includes, types, functions, or expressions are visible in this chunk. It depends only on the C preprocessor. The final `#endif` indicates an include guard or conditional region exists earlier in the file but is outside the provided chunk.

**Integration role:** These constants likely serve as hardware-register default tables for GC 9.0-related driver code. The `mm*` and `ix*` prefixes separate visible register naming families, while address-block comments provide organization for generated or hardware-spec-derived consumers. The values are ABI/hardware-contract relevant: downstream code may compare live register values, initialize blocks, or restore state using these exact constants.

**Risks:** Values are untyped macros, so consumers must handle 32-bit register width explicitly, especially for all-ones values like `0xffffffff`. Manual edits are risky because many patterns are repetitive but not uniform, for example `mmCGTS_CU1_TA_SQC_CTRL_REG_DEFAULT` differs from some other CU entries. Since this is a partial view, missing earlier definitions may contain related guards, comments, or generator metadata needed before modifying.

**Study notes:** Treat this as declarative hardware data, not executable logic. Focus on address-block grouping and repeated register families when navigating it. For changes, prefer comparing against the authoritative hardware register source or generated output rather than editing isolated constants by hand.

# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h/chunk-8ccaec9e7cd5-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h/chunk-8ccaec9e7cd5-00002-of-00003_research.md` |
| 3 | 524288-546818 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h/chunk-8ccaec9e7cd5-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-8ccaec9e7cd5-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h`

This chunk is the beginning of an AMD GPU register-default header for GC 11.0.0. It contains only preprocessor constants: `reg*_DEFAULT` macros mapping hardware register symbolic names to 32-bit reset/default values. The file is protected by `_gc_11_0_0_DEFAULT_HEADER` and has no includes, functions, structs, or executable logic in the visible range.

Important configuration groups are organized by `// addressBlock:` comments. Visible blocks cover SDMA engines (`gc_sdma0_sdma0dec`, `gc_sdma0_sdma1dec`), GRBM, CP/CPC/CPF command processor state, primitive assembly, shader/SQ/SPI state, texture/GDS/RB/GCEA blocks, VM/L2 translation registers, graphics context state, PF/VF-visible registers, RLC, RMI, DIDT, and UTCL1. The SDMA sections expose repeated queue defaults for queues 0-7 on both SDMA0 and SDMA1, including ring buffer control/base/read/write pointers, IB state, doorbells, AQL control, preemption, and mid-command data. Many stateful runtime registers default to `0x00000000`, while notable nonzero sentinels/config values include `0xfedcbaef`/`0xfedcbadf` CP ring/HQD base defaults, `0xdef0def0` CP header dumps, `0x00000545` GB address config defaults, `0x01fffe00` GCVM context controls, and repeated VM/GDS per-VMID defaults.

Dependencies are implicit rather than C-level: consumers must pair these names with matching register-address and bitfield headers for GC 11.0.0. This header supplies values only; it does not define register offsets, masks, shifts, or access methods. Integration role is likely as generated ASIC metadata used by AMDGPU driver code, diagnostics, reset/initialization tables, or register dumps to compare programmed hardware state against known defaults.

Risks are mostly maintenance and hardware-contract risks. The constants are untyped macros, so accidental use with the wrong ASIC generation or wrong register offset header would compile cleanly but produce invalid hardware programming. Repeated patterned sections, especially SDMA queue and VM context blocks, are easy to regenerate incorrectly or partially edit by hand. Several values appear to encode reserved or hardware-tuned bitfields, so changing them without the matching register spec is unsafe. This is only chunk 1 of 3 and ends mid-definition at `regGCRD_SA1_TARGETS_DISABLE_DEFAULT`, so the visible file is incomplete and should not be treated as a complete header.

Study notes: read this as data, not logic. The useful structure is the address-block grouping and naming convention: `reg` + hardware block/register name + `_DEFAULT`. For compiler or binary-tooling work, these macros are relevant as symbolic constants that may appear in preprocessed driver code, register initialization tables, or MMIO trace interpretation. Cross-reference any use with the matching GC 11.0.0 register offset/mask headers before assigning meaning to individual bits.

### Chunk 2: `chunk-8ccaec9e7cd5-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h`

This chunk is a generated-style AMDGPU ASIC register default header for GC 11.0.0. It defines preprocessor constants mapping register or indirect-register names to their hardware reset/default values, using the pattern `reg*_DEFAULT` for MMIO-visible registers and `ix*_DEFAULT` for indexed/indirect registers.

Important visible register groups are organized by `// addressBlock:` comments. The chunk covers PF-only blocks, graphics user config, command processor/MES/MEC RS64 defaults, GUS/GL1/GL2/CH cache/interconnect defaults, performance counter data/select registers, GFX IMU, GDFLL/RTAVFS, RLC/RLCS power and firmware-control registers, hypervisor/SR-IOV-related registers, SDMA microcode registers, PSP/security-facing registers, and CAC indexed defaults.

Key configuration values include nonzero defaults for control/status registers such as `regGC_CAC_CTRL_1_DEFAULT`, `regGC_THROTTLE_CTRL_DEFAULT`, `regCP_DMA_CNTL_DEFAULT`, `regGRBM_GFX_INDEX_DEFAULT`, `regSPI_CONFIG_CNTL*_DEFAULT`, `regCP_MES_CNTL_DEFAULT`, `regCP_MEC_RS64_CNTL_DEFAULT`, cache controls like `regGL2C_CTRL_DEFAULT`, power/RLC controls like `regRLC_CNTL_DEFAULT`, `regRLC_CGTT_MGCG_OVERRIDE_DEFAULT`, and virtualization defaults like `regRLC_GPU_IOV_VF_MASK_DEFAULT`. Many counter, scratch, address, fence, interrupt, and firmware RAM/data registers default to zero, indicating runtime initialization elsewhere is expected.

Dependencies are purely C preprocessor-level: this chunk declares constants only and has no functions, types, includes, or executable logic visible. Its consumers are likely other AMDGPU GC 11.0.0 register headers or driver code that need canonical reset values when programming, dumping, validating, or restoring ASIC state. The file’s integration role is ABI/binary-tooling-relevant because these numeric constants mirror hardware register reset state; incorrect values can affect firmware loading, GPU initialization, power management, virtualization, profiling, or debugging paths.

Risks are mostly data integrity risks. The values are opaque hardware contracts, so typo-level changes can cause subtle device bring-up or runtime failures. The file is also highly repetitive, making review difficult and increasing the chance of copy/paste or generation drift. The chunk starts and ends mid-file, including a final truncated `#define ix`, so the surrounding include guard, complete macro set, and generator provenance are not visible here.

Study notes: read this as a register database, not hand-written control flow. Use the `addressBlock` comments to map related defaults to hardware domains, then cross-reference matching address and mask/shift headers when interpreting bit meanings. Pay particular attention to nonzero defaults, repeated per-instance patterns such as SDMA0/SDMA1 and aperture 0-15 ranges, and PF/hypervisor/PSP blocks where defaults may affect isolation or secure firmware interactions.

### Chunk 3: `chunk-8ccaec9e7cd5-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h`

This chunk is the tail of an AMDGPU generated/default-register header for GC 11.0.0 hardware. It defines reset/default values for indirect GPU registers as C preprocessor macros, grouped by `addressBlock` comments.

Important visible symbols are all `*_DEFAULT` macros. The visible groups include fixed-pattern performance counter defaults, `secacind` defaults (`ixSE_CAC_ID_DEFAULT`, `ixSE_CAC_CNTL_DEFAULT`), a large `grtavfsind` range (`ixRTAVFS_REG0_DEFAULT` through `ixRTAVFS_REG194_DEFAULT`), and `sqind` shader queue debug/wave-state defaults such as `ixSQ_WAVE_ACTIVE_DEFAULT`, `ixSQ_WAVE_STATUS_DEFAULT`, `ixSQ_WAVE_PC_LO_DEFAULT`, `ixSQ_WAVE_EXEC_LO_DEFAULT`, and `ixSQ_WAVE_EXEC_HI_DEFAULT`.

Most values are `0x00000000`, but several RTAVFS registers have nonzero defaults: early registers use `0x01000000`, `ixRTAVFS_REG32` through `ixRTAVFS_REG42` use `0x000000ff`, `ixRTAVFS_REG43` and `ixRTAVFS_REG44` contain distinctive calibration-looking constants, and later ranges mix `0x01000000`, `0x00000100`, and sparse nonzero values such as `ixRTAVFS_REG189_DEFAULT 0x0007d12c` and `ixRTAVFS_REG193_DEFAULT 0x00000001`. `ixSE_CAC_CNTL_DEFAULT` is also nonzero at `0x000000ff`.

There are no functions, structs, includes, or runtime logic in this visible portion. Integration is by textual inclusion: other AMDGPU GC register code can use these macros when comparing, programming, dumping, or documenting expected hardware register reset state.

Risks are typical for generated hardware headers: a wrong constant can silently misconfigure hardware or invalidate diagnostics, and renaming/removing a macro can break users that rely on exact register names. The first visible line appears truncated by the chunk boundary (`FIXED_PATTERN_PERF_COUNTER_5_DEFAULT` lacks the leading `#define ix...` in the provided view), so it should not be treated as representative of the actual full file without checking the preceding bytes. The file closes with `#endif`, indicating this is the end of a guarded header.

Study notes: read this as data, not behavior. The `addressBlock` comments are the main structure. For ABI/binary-tooling work, the macro names and literal hex values are the meaningful interface because downstream code may compile these constants directly into register programming or validation paths.

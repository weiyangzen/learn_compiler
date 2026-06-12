# Chunk Research: chunk_d37e5cbda7c1_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h`
Line range: 2946-5888

## Scope

This chunk is a middle slice of the generated AMD GC 10.3.0 register-default header. It contains C preprocessor constants named `mm*_DEFAULT`, each mapping one generated graphics, cache, VM, RLC, hypervisor, PSP, or SDMA register symbol to its reset/default value.

The range is data-only. It contains no structs, enums, functions, inline helpers, loops, conditionals, or executable statements. It starts in the middle of the preceding graphics register area at `mmPA_CL_VPORT_YSCALE_15_DEFAULT`, continues through many complete `// addressBlock:` sections, and ends inside `gc_sdma3_sdma3dec` at `mmSDMA3_AQL_STATUS_DEFAULT`. The include guard and file license are outside this chunk, and the closing `#endif` is later in the file.

Visible address-block boundaries include `gc_gfxudec`, `gc_cprs64dec`, `gc_gusdec`, `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, `gc_perfddec`, `gc_gcvml2prdec`, `gc_gcvml2perfddec`, SDMA0-3 performance blocks, `gc_perfsdec`, GCVML2 performance/privilege blocks, `gc_grtavfsdec`, `gc_rlcdec`, `gc_rlcrdec`, `gc_rlcsdec`, `gc_pwrdec`, `gc_hypdec`, SDMA0-3 hypervisor blocks, `gc_gcvmsharedhvdec`, `gc_pspdec`, `gc_gcvml2pspdec`, full `gc_sdma2_sdma2dec`, and the start of `gc_sdma3_sdma3dec`.

## APIs And Data Defined

- The public surface is 2,836 visible `#define` macros with names shaped as `mm<REGISTER>_DEFAULT`.
- The macro values are 32-bit hexadecimal defaults, usually `0x00000000`, with important non-zero reset values for selected control/status registers.
- These macros are not offsets or masks. They are default register values paired with the sibling generated headers `gc_10_3_0_offset.h` and `gc_10_3_0_sh_mask.h`.
- The early part of the chunk completes graphics pipeline state defaults: viewport/user-clip-plane registers, SPI pixel shader inputs and shader output formats, SX blend controls, CB blend/color controls, VGT draw/tessellation/streamout registers, DB/PA/SC state, GDS and OA counters, shader program registers, and CP/GRBM/GFX user registers.
- `gc_cprs64dec` defines CP MES defaults, including program-counter, control, pipe priority, process quantum, GP, scratch, and debug register defaults.
- `gc_gusdec`, `gc_gl1dec`, `gc_chdec`, and `gc_gl2dec` define GPU memory/cache arbitration, cache-control, pipe-steering, DRAM-burst, error/status, and address-match defaults.
- `gc_perfddec` and `gc_perfsdec` define repeated performance counter select, select1, low/high result, control, and result-control defaults for CPG/CPC/CPF/CP, SPI, SQ, GCEA, SX, TCP, GL2C/GL2A, GL1C/GL1A, CHC/CHA/CHCG, GUS, GCVML2, SDMA, RLC SPM, and RMI families.
- `gc_rlcdec`, `gc_rlcrdec`, and `gc_rlcsdec` define RLC microcontroller/power-management defaults: RLC control/status, GPM timers, load-balancing masks, power-gating masks and delays, SPM accumulation state, doorbell controls, interrupt disables, UTCL1/UTCL2 controls, RLCS exception/auxiliary registers, clock controls, and scheduler/status defaults.
- `gc_hypdec`, SDMA hypervisor blocks, `gc_gcvmsharedhvdec`, `gc_pspdec`, and `gc_gcvml2pspdec` define virtualization, IOV, VM, protected register, PSP, firewall, and GCVM L2 ID/IOMMU defaults.
- `gc_sdma2_sdma2dec` defines a complete SDMA2 default map for public SDMA engine registers plus GFX, PAGE, and RLC0-RLC7 queue contexts.
- `gc_sdma3_sdma3dec` begins the matching SDMA3 default map and is incomplete in this chunk.

Representative non-zero values visible in this chunk include:

- Graphics setup defaults such as `mmPA_SC_MODE_CNTL_1_DEFAULT 0x06000000`, `mmIA_MULTI_VGT_PARAM_DEFAULT 0x000000ff`, `mmGRBM_GFX_INDEX_DEFAULT 0xe0000000`, and `mmPA_SC_SCREEN_EXTENT_*` min/max values.
- CP/MES defaults such as `mmCP_MES_PRGRM_CNTR_START_DEFAULT 0x00000800`, `mmCP_MES_CNTL_DEFAULT 0x40000000`, pipe priority defaults of `0x00000002`, and process quantum defaults of `0x00000008`.
- Cache/fabric defaults such as `mmGUS_*PRI*`, `mmGL2C_CTRL_DEFAULT 0xf37fff7f`, `mmGL2C_CTRL2_DEFAULT 0x1402002f`, and `mmGL2_PIPE_STEER_*_DEFAULT 0x32103210`.
- Performance selector sentinels such as `0x000fffff`, `0x000003ff`, `0x0000ffff`, and result-control defaults such as `0x04000000`.
- RLC defaults such as `mmRLC_CNTL_DEFAULT 0x00000001`, timer interval defaults of `0x00000063`, all-WGP masks of `0xffffffff`, and doorbell controls of `0x00260000`.
- Virtualization and hypervisor defaults such as SDMA context register type masks `0xfffdf79f`, `0x003fbcff`, `0x00000fff` and public register type masks `0xf4000000`, `0x30003882`, `0x5c46e880`, `0x20000004`.
- SDMA2/SDMA3 engine defaults such as `POWER_CNTL 0x40000050`, `CNTL 0x000000c2`, `STATUS_REG 0x46dee557`, `UTCL1_CNTL 0xd0000191`, `TLBI_GCR_CNTL 0x40180454`, queue `RB_CNTL` defaults `0x80840000` for GFX/PAGE and `0x80040000` for RLC queues, `IB_CNTL 0x00000100`, and `RB_AQL_CNTL 0x00004000`.

## Control Flow

There is no runtime control flow in this chunk. The macros become compile-time constants after inclusion.

The typical consuming flow is:

1. GC 10.3.0 code includes `gc_10_3_0_offset.h`, `gc_10_3_0_sh_mask.h`, and `gc_10_3_0_default.h`.
2. Register helper code uses offset macros to address MMIO registers and mask/shift macros to update fields.
3. Default macros may seed register programming, reset/restoration tables, MQD/context setup, or validation against hardware reset expectations.
4. Runtime code writes derived values to hardware with SOC15/AMDGPU register helpers; this header only supplies constants used by that later code.

Incorrect defaults can change runtime behavior indirectly by causing initialization code to preserve, seed, or compare against the wrong hardware state, especially for queue controls, RLC power management, VM/IOV masks, performance counters, and SDMA contexts.

## State And Data Effects

- This chunk has no mutable software state and performs no hardware reads or writes by itself.
- Its constants describe reset/default state for GC 10.3.0 MMIO registers.
- Hardware state represented by this range includes rasterization/viewport/shader/CB/DB/VGT state, CP/MES state, global data share state, graphics cache and fabric arbitration state, performance counter programming, RLC firmware/power/doorbell/interrupt state, virtualization and protected access state, GCVM/UTCL translation state, PSP-visible GCVM controls, and SDMA2/SDMA3 engine and queue state.
- Many defaults are replicated across instances or queues. SDMA2 has repeated GFX, PAGE, and RLC0-RLC7 queue register shapes, and the SDMA3 block starts with the same engine-wide pattern.
- Non-zero defaults are semantically important. Values such as all-ones masks, performance-counter sentinel selects, queue status values, doorbell controls, and cache/UTCL control bits should not be normalized to zero by tooling.
- Address-block comments are not executable, but they document register ownership and help consumers or generators keep default values aligned with offset and mask headers.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c` directly includes `gc/gc_10_3_0_default.h` together with `gc_10_3_0_offset.h` and `gc_10_3_0_sh_mask.h`.
- The sibling generated headers `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h` and `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h` provide the register addresses and field masks/shifts needed to make these default values actionable.
- Runtime register access depends on AMDGPU/SOC15 helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and `REG_SET_FIELD`/`REG_GET_FIELD` style mask helpers in consuming code.
- Field semantics for each default value are external to this chunk and require the matching mask header plus hardware documentation or generated register database.
- Neighbor GC default headers such as `gc_9_0_default.h` and `gc_10_1_0_default.h` contain similar macro families and can be useful comparisons, but this file is the GC 10.3.0 contract.

## Risks And Invariants

- Numeric fidelity is the core invariant. A changed default can silently alter low-level hardware initialization while leaving C compilation unaffected.
- Macro names are part of a token-pasting API. Renaming, reordering suffixes, or changing instance numbers can break generated register table code or compile-time references.
- Zero defaults are common but not proof that a register is unimportant. Many zero-valued registers are programmable addresses, write pointers, scratch data, queue bases, counters, or status latches that must reset cleanly.
- Repeated SDMA queue blocks are intentionally similar. Mechanical edits must preserve per-queue prefixes such as `GFX`, `PAGE`, and `RLC0` through `RLC7`; copying a value to the wrong queue macro would compile but describe the wrong hardware context.
- Performance counter defaults use repeated sentinel values such as `0x000fffff` and `0x000003ff`. Validators should treat those as generated reset values rather than suspicious out-of-range event selections.
- All-ones masks in RLC, GCVM, GL2, and IOV defaults are intentional generated values in this chunk and should not be simplified.
- The requested slice starts and ends mid-file. Chunk-local completeness checks will see partial families at both boundaries.
- Because this is generated ASIC data, hand edits are higher risk than regeneration from the authoritative register database unless a patch is tied to a documented hardware correction.

## Unresolved Cross-Chunk References

- Lines before 2946 contain the file license, include guard, earlier SDMA0/SDMA1 and graphics/default families, and the beginning of the register family that this chunk enters mid-stream.
- The beginning of this chunk is a continuation from earlier `PA_CL_VPORT_*` definitions; viewport indices 0-14 and preceding graphics defaults are outside this requested range.
- Lines after 5888 contain the rest of `gc_sdma3_sdma3dec`, including SDMA3 queue defaults after `mmSDMA3_AQL_STATUS_DEFAULT`, later address blocks, and the closing include guard.
- Field-level meaning of each bit in non-zero defaults is unresolved inside this chunk; it depends on `gc_10_3_0_sh_mask.h` and hardware register documentation.
- Absolute MMIO targets are unresolved from this default header alone; they require `gc_10_3_0_offset.h`, SOC15 base-index data, and the register access macros used by consumers.
- Runtime paths that decide when defaults are written, compared, or overridden are outside this header, mainly in AMDGPU GC/GFXHUB, SDMA, RLC, VM, virtualization, and queue-management code.

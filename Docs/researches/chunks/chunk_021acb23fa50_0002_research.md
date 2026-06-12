# Chunk Research: chunk_021acb23fa50_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h`
Line range: 2932-5859

## Scope

This chunk is a middle slice of the generated AMD GC 11.0.0 register-default header. It contains C preprocessor constants for hardware reset/default values, grouped by `// addressBlock:` comments. The range starts at `regGCRD_CREDIT_SAFE_DEFAULT` inside the tail of the preceding `gc_pfonly_utcl1dec` block and ends mid-`gccacind` at `ixFIXED_PATTERN_PERF_COUNTER_5_DEFAULT`.

The content is data-only. It defines 2,805 `#define` macros in this range, with 612 nonzero defaults. There are no functions, structs, enums, inline helpers, conditionals, loops, or executable C statements.

## APIs And Data Defined

The exported API surface is the set of macro names ending in `_DEFAULT`. Consumers include this header and use these constants as seed values for hardware register programming, MQD setup, VM/MMU setup, performance counter setup, reset defaults, or firmware/virtualization register tables.

Visible address blocks and their main macro families are:

- Boundary carry-in from `gc_pfonly_utcl1dec`: `regGCRD_CREDIT_SAFE_DEFAULT`.
- `gc_pfonly_pmmdec`, `gc_pfonly_tcpdec`, `gc_pfonly_gdsdec`, and `gc_sedcdec`: PMM/GCR, TCP, GDS, and SEDC defaults such as `regGCR_GENERAL_CNTL_DEFAULT`, `regTCP_CNTL2_DEFAULT`, and `regSEDC_GL1_GL2_OVERRIDES_DEFAULT`.
- `gc_pfonly_gccacdec`: GC and shader-engine CAC/EDC/throttle/power-break defaults, including `regGC_CAC_CTRL_*_DEFAULT`, `regGC_EDC_*_DEFAULT`, `regGC_THROTTLE_*_DEFAULT`, many `regGC_CAC_WEIGHT_*_DEFAULT` and `regSE_CAC_WEIGHT_*_DEFAULT` macros, and CAC indirect index/data defaults.
- `gc_pfonly2_spidec`: SPI compute-unit resource reservation defaults for CUs 0-15 and enable registers.
- `gc_gfxudec`: broad graphics user-default registers for CP, GRBM, VGT, PA/SC, SQ, GDS, and SPI. Notable nonzero defaults include `regCP_DMA_CNTL_DEFAULT`, `regGRBM_GFX_INDEX_DEFAULT`, `regVGT_TF_RING_SIZE_DEFAULT`, and screen extent defaults.
- `gc_cprs64dec`: CP/MES RS64 and HQD/MQD/queue defaults. This block provides many defaults used by MES queue setup, including `regCP_HQD_EOP_CONTROL_DEFAULT`, `regCP_MQD_CONTROL_DEFAULT`, `regCP_HQD_PQ_CONTROL_DEFAULT`, `regCP_HQD_PERSISTENT_STATE_DEFAULT`, `regCP_HQD_IB_CONTROL_DEFAULT`, `regCP_HQD_IQ_TIMER_DEFAULT`, and `regCP_HQD_QUANTUM_DEFAULT`.
- `gc_gusdec`, `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, and `gc_gl1hdec`: GUS IO priority/queueing, GL1/GL2 cache, CH arbitration, and GL1H defaults.
- `gc_perfddec`, `gc_gcvml2perfddec`, `gc_gcvml2prdec`, `gc_sdma0_sdma0perfddec`, and `gc_sdma0_sdma1perfddec`: performance counter data/result registers, mostly zero-valued.
- `gc_perfsdec`, `gc_gcvml2perfsdec`, `gc_gcvml2pldec`, `gc_sdma0_sdma0perfsdec`, and `gc_sdma0_sdma1perfsdec`: performance counter select/config/mode defaults. Many select fields default to sentinel-like all-ones masks such as `0x000fffff` or `0x000003ff`, and result-control defaults commonly use `0x04000000`.
- `gc_gfx_imu_gfx_imudec`: GFX IMU command/message, interrupt priority, RAM access, reset/vector, telemetry, and gasket defaults.
- `gc_gdfll_gdfll_dec`, `gc_gdfll_se_gdfll_dec`, `gc_grtavfs_grtavfs_dec`, `gc_grtavfsdec`, and `gc_grtavfs_se_grtavfs_dec`: GDFLL EDC hysteresis and RTAVFS address/data/control defaults.
- `gc_rlcdec` and `gc_rlcsdec`: RLC/RLCS control, timers, counters, SRAM/DRAM addressing, CGCG, IMU interface, F32, and exception defaults.
- `gc_pwrdec`: clock-gating and power-control defaults for CGTS/CGTT/CGCG/ICG families and TA/SQC/SQG controls.
- `gc_cphypdec`, `gc_hypdec`, `gc_sdma0_sdma0hypdec`, `gc_sdma0_sdma1hypdec`, and `gc_gcvmsharedhvdec`: hypervisor/virtualization visible CP, GRBM, IH cookie, RLCV timer, SDMA self-load/F32, and per-VF VM framebuffer size/offset defaults.
- `gc_pspdec`, `gc_gcvml2pspdec`, and `gc_gfx_imu_gfx_imu_pspdec`: PSP-facing MES/RLC firmware violation registers, VM MARC base/reloc/length/mapping registers, translation fault controls, and GFX IMU RLC bootloader/I-RAM defaults.
- `gccacind`: indirect CAC accumulator and LUT defaults, ending in this chunk at `ixFIXED_PATTERN_PERF_COUNTER_5_DEFAULT`.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is textual grouping by generated address block.

The indirect consuming flow is:

1. A GC 11.x implementation includes `gc_11_0_0_offset.h`, `gc_11_0_0_sh_mask.h`, and this default header.
2. Driver code initializes local variables or hardware queue descriptors from selected `*_DEFAULT` macros.
3. Code modifies specific fields with register-field helpers or writes the resulting value through MMIO/register access helpers.
4. Hardware observes those values as initial register programming, queue configuration, VM fault behavior, performance counter configuration, firmware boot setup, or virtualization state.

Concrete include consumers visible in this repository are `amdgpu/gfxhub_v3_0.c`, `amdgpu/sdma_v6_0.c`, `amdgpu/mes_v11_0.c`, `amdgpu/mes_v12_0.c`, and `amdgpu/mes_v12_1.c`.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its macros are compile-time constants.

State affected by consumers includes:

- MES/CP queue and MQD state through CP HQD/MQD defaults.
- GFX VM and GCVML2 behavior through VM L2, MARC, translation bypass, and fault-control defaults.
- SDMA setup through SDMA performance and hypervisor/self-load defaults.
- Power, clock, throttle, CAC, EDC, GDFLL, and RTAVFS behavior through nonzero control defaults.
- RLC/RLCS firmware, timer, exception, and CGCG-visible state.
- Performance monitor selection/configuration defaults across CP, graphics, GUS, GCVML2, and SDMA blocks.
- PSP/IMU firmware handoff state through bootloader, I-RAM, and PSP-visible register defaults.

Most macros are zero-valued reset defaults. The nonzero defaults are the high-risk values because they encode enabled bits, sentinel masks, timer intervals, initial priorities, base controls, and default remap/priority patterns.

## Dependencies

- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`.
- Matching field masks and shifts are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`.
- Direct include users found in this tree are:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0.c`
- MES files use several CP defaults from this chunk when initializing MQD/HQD fields.
- `gfxhub_v3_0.c` uses VM/L2 defaults from this header family; some of those specific macros are outside this chunk, so the file-level dependency spans adjacent chunks too.
- `sdma_v6_0.c` includes this header family for SDMA defaults; this chunk contains SDMA performance/hypervisor defaults, while queue defaults used directly by that file may be in another chunk.

## Risks And Invariants

- Numeric values are an ASIC contract. Changing a single constant can silently alter hardware initialization even when C compilation still succeeds.
- Macro names are part of the API. Token-pasting and direct references depend on exact prefixes such as `reg` versus `ix`, block names, instance numbers, and `_DEFAULT` suffixes.
- The generated block order is not runtime control flow, but it is useful for auditability. Manual regrouping can hide whether a macro belongs to PF-only, PSP, hypervisor, performance, or indirect-register space.
- Many families are repeated by index or instance, such as `SE0`-`SE5`, CU 0-15 reservations, VMID/MARC entries 0-15, SDMA0/SDMA1, performance counter 0/1, and fixed-pattern counters. Off-by-one edits would compile but seed the wrong hardware lane or instance.
- All-zero defaults are common and intentional. A blanket "zero means unused" assumption would be wrong for status, counter, index/data, and firmware handoff registers.
- All-ones or mask-like defaults such as `0x000fffff`, `0xffffffff`, and `0x0001ffff` appear intentionally in performance select, address match, or VM mapping contexts; validators must distinguish these from accidental placeholder values.
- This chunk starts and ends at arbitrary line boundaries, not address-block boundaries. Chunk-local completeness checks will falsely flag incomplete blocks unless coordinated with neighboring chunks.

## Unresolved Cross-Chunk References

- The `gc_pfonly_utcl1dec` block begins before line 2932. This chunk only sees its final `regGCRD_CREDIT_SAFE_DEFAULT` macro; the rest of the UTCL1/GCRD defaults are in the previous chunk.
- The `gccacind` block continues after line 5859 with `ixFIXED_PATTERN_PERF_COUNTER_6_DEFAULT` through `ixHW_LUT_UPDATE_STATUS_DEFAULT`; `secacind`, `grtavfsind`, `sqind`, and the closing `#endif` are also outside this chunk.
- Field-level interpretation requires the matching `gc_11_0_0_sh_mask.h`; default values alone do not reveal which bits are enabled.
- Address-level interpretation requires the matching `gc_11_0_0_offset.h` and SOC15 base/index machinery; this header provides values but not register addresses.
- The generator or source database for this header is not visible here, so the authoritative reason for particular nonzero defaults, reserved fields, and repeated masks remains external.

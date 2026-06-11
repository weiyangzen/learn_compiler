## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`

This chunk is a generated-style C header fragment defining register offset macros for AMD GPU Graphics Core `gc_9_4_2`. It contains only preprocessor constants: `reg...` symbols for MMIO/register offsets, paired `..._BASE_IDX` values, plus `ix...` symbols for indexed register spaces.

Important visible register groups are organized by `// addressBlock` comments with base addresses:

- RLC block continuation: `regRLC_*` around `0x4c18`-`0x4f30`, including interrupt/status, load balancing, power gating, GPM/SRM controls, SERDES access, clock counters, semaphores, UTCL1/UTCL2 controls, and EDC/DSM counters. These mostly use `_BASE_IDX 1`.
- `gc_rmi_rmidec`: `regRMI_*` controls/status/configuration around offsets `0x0780`-`0x07a0`.
- `gc_shdec`: shader-stage programming registers for PS/VS/GS/ES/HS/LS and compute dispatch registers. This includes shader program address/resource registers such as `regSPI_SHADER_PGM_LO_PS`, stage user data arrays `regSPI_SHADER_USER_DATA_*_0..31`, and compute dispatch configuration such as `regCOMPUTE_DIM_X`, `regCOMPUTE_PGM_LO`, `regCOMPUTE_RESOURCE_LIMITS`, and `regCOMPUTE_USER_DATA_0..15`.
- `gc_shsdec`: shader/SPI status, lifetime, load-balance, trap-screen, and CU mask registers.
- `gc_spipdec`: SPI arbitration, wave debug/trap controls, compute queue reset, and CU resource reservation registers.
- `gc_sqdec`: shader queue/SQC/LDS configuration, debug/status, trap base/memory address registers, instruction category aliases, thread trace words, resource descriptor words, and cache UTCL1 controls.
- `gc_tcdec`, `gc_tcpdec`, `gc_tpdec`: texture/cache pipeline controls, watchpoint registers, cache policies, EDC/DSM/status, and texture/data path control registers.
- `gc_utcl2_*`: ATC/VM L2, L2TLB, performance counters, VM context, invalidation engines, page table base/start/end address registers, shared PF/VF virtualization registers, and PCIe ATS controls.
- `gccacind`: indexed `ixGC_CAC_*` power/accounting weight/control symbols; the chunk ends truncated at `ixGC_CAC_WEIGHT_SPI_0`.

Dependencies are implicit C preprocessor usage only. Consumers likely include AMD DRM GPU driver code that uses these macros with register read/write helpers or register field headers. This file provides numeric ABI-like hardware offsets; it does not define bit fields, access functions, types, validation, or runtime behavior in the visible chunk.

Integration role: this header maps symbolic register names to hardware offsets and base-index selectors for the `gc_9_4_2` ASIC. Driver code can use these names instead of hard-coded addresses when programming shader state, compute dispatch state, cache/TLB behavior, VM contexts, RLC power management, debug/tracing, and performance counters.

Risks and caveats:

- The chunk begins mid-file with a dangling-looking `S_NONCU_MASTER_BUSY_1_BASE_IDX 1`, so surrounding macro context is unavailable.
- The chunk ends mid-definition at `#define ixGC_CAC_WEIGHT_SPI_0 0x`, so this partial view is not syntactically complete.
- Many distinct symbolic names intentionally share the same offset, especially SQ instruction category aliases at `0x037f` and thread-trace word aliases at `0x03b0`/`0x03b1`; consumers must know the selected indirect/indexed mode or interpretation.
- `_BASE_IDX` differs by block, commonly `0` for lower MMIO regions and `1` for higher/perf/VF-style regions. Mixing an offset with the wrong base index would target the wrong register aperture.
- Numeric values are hardware-contract data. Manual edits are high risk unless synchronized with the authoritative register database/spec.

Study notes: treat this file as register metadata, not logic. The main thing to learn is the naming taxonomy: `reg` for direct register offsets, `ix` for indexed registers, suffixes like `_LO/_HI`, `_CNTL`, `_STATUS`, `_EDC`, `_DSM`, `_PERFCOUNTER`, and repeated stage/user-data arrays. For compiler or ABI research, the shader program/resource/user-data and compute dispatch registers are the most directly relevant visible symbols.

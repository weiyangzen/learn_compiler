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

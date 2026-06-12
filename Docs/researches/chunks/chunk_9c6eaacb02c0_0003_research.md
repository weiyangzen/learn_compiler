# Chunk Research: chunk_9c6eaacb02c0_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`
Line range: 9230-13904

## Scope

This chunk is a middle slice of the generated AMD GCA/GFX 8.1 register bitfield mask header. It contains preprocessor definitions for hardware register fields, where each field is represented by a `*_MASK` constant and a matching `*__SHIFT` constant. The range is data-only C preprocessor content: it has no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries.

The chunk starts inside the `RLC_ROM_CNTL` field list at `RLC_ROM_CNTL__EFUSE_DISTRIB_EN__SHIFT`, so the corresponding mask and earlier `RLC_ROM_CNTL` fields are in the previous chunk. It ends inside `SQC_DSM_CNTL` after `SQC_DSM_CNTL__SEL_DATA_ICACHE_BANKD__SHIFT`, so later SQC DSM fields and the remainder of the header are in the next chunk.

## APIs And Data Defined

- The public API surface is 4,675 `#define` lines: 2,337 mask constants and 2,338 shift constants across 592 visible register names. The one-extra shift is caused by the chunk opening after a mask from the previous chunk.
- Macro names follow the generated convention `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`. Consumers combine these with register offsets from the matching `gfx_8_1_d.h` header and AMDGPU MMIO helpers.
- Many full-register fields use `0xffffffff` masks with shift `0`, including counter, data, address, user-data, program-base, and response registers.
- Reserved or unused fields are explicitly represented, so downstream read-modify-write code can preserve or avoid bits that are not part of the documented field interface.

Major visible register families include:

- RLC power, clock, firmware, and general-purpose management: `RLC_GPM_STAT`, `RLC_PG_CNTL`, `RLC_CGCG_CGLS_CTRL`, `RLC_CGCG_RAMP_CTRL`, dynamic/static CU power-gating masks, load-balancing masks, RLC thread controls, VMID/thread mappings, SERDES read/write controls, scratch/general registers, SRM commands/status, CP response and scheduler fields, SMU command/message/argument fields, SPM ring and sample-delay controls, and GPU IOV fields.
- SPI pixel-shader input interpolation and attribute control: `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, barycentric/interpolation controls, shader color/position/Z format fields, and PS/VS output controls.
- SPI debug, trap, performance, queue, and resource controls: `SPI_CDBG_SYS_*`, `SPI_GDBG_*`, trap screen base/mask registers, reset/debug/busy fields, compute queue reset/context-save fields, per-CU reserve and reserve-enable fields, perfcounter select/counter/bin fields, wave lifetime limit/status fields, and CS queue active counters.
- CGTS/CGTT clock-gating and per-CU block controls: state-machine controls, readback selectors, TCC disable masks, `CGTS_CU0_*` through `CGTS_CU15_*` fields for SP0/SP1, LDS/SQ, TD/TCP, TA or TA/SQC controls, plus SPI/PC/BCI clock-control override and hysteresis fields.
- Shader program state for PS, VS, GS, ES, HS, and LS stages: TBA/TMA/program base low/high fields, `SPI_SHADER_PGM_RSRC1_*`, `SPI_SHADER_PGM_RSRC2_*`, `SPI_SHADER_PGM_RSRC3_*`, and `SPI_SHADER_USER_DATA_*_0` through `_15`.
- SQ/SQC control fields at the end of the chunk: `SQ_CONFIG`, `SQC_CONFIG`, `SQC_CACHES`, `SQC_WRITEBACK`, and the start of `SQC_DSM_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The control effect is indirect: C code includes the header and uses these constants to compose bitfield values for MMIO reads, writes, and read-modify-write updates.

Typical consuming flow is:

1. GFX 8.x driver code includes a GCA register offset header and a matching shift/mask header.
2. Code reads or prepares a 32-bit register value through `RREG32`, `WREG32`, or helper macros/functions that build field values from `FIELD__SHIFT` and `FIELD_MASK`.
3. The mask selects the hardware field bits, and the shift positions the logical value into or out of that field.
4. The resulting value programs RLC power management, shader setup, clock gating, debug/trap state, performance counters, or cache/SQ behavior.

Visible direct consumer examples in this tree include `gfx_v8_0.c` polling `RLC_GPM_STAT__GFX_CLOCK_STATUS_MASK` and `RLC_GPM_STAT__GFX_POWER_STATUS_MASK` during GFX power-gating state transitions. This exact `gfx_8_1_sh_mask.h` file was not directly included by the sampled `gfx_v8_0.c`; instead that file includes `gfx_8_0_sh_mask.h`, which contains closely related macro names. GFX 8.1 consumers may be generated, conditionally included elsewhere, or absent from this reduced tree.

## State And Data Effects

- The chunk has no mutable software state and performs no IO by itself.
- Its constants define the bit-level contract for MMIO register state in GFX 8.1 hardware.
- State affected by consumers includes RLC firmware and power-gating state, CU power masks, RLC/SMU and RLC/CP mailboxes, SPM performance monitoring buffers, shader stage program resources, user SGPR data registers, trap/debug handling, per-CU resource reservation, wave lifetime counters, SPI/SQ/SQC cache and debug controls, and clock-gating override/hysteresis state.
- `*_MASK` values are the legal bit windows for fields; `*__SHIFT` values are the extraction/insertion offsets. These two definitions are inseparable for correct field packing.
- For 64-bit or address-like register pairs, such as low/high program bases and TBA/TMA registers, this chunk supplies the field widths but not the sequencing rules or address alignment requirements used by callers.

## Dependencies

- The matching offset definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_d.h`; this chunk only defines fields, not register addresses.
- Neighbor GFX headers such as `gfx_8_0_sh_mask.h` and later `gc_*_sh_mask.h` define similar fields for related ASIC generations. Consumers must include the correct ASIC version because bit layouts can differ subtly even when names match.
- AMDGPU register access depends on driver helpers and macros such as `RREG32`, `WREG32`, field-setting macros, and read-modify-write helpers in the surrounding AMDGPU code.
- Correct use depends on generated register offsets (`mm...` constants), ASIC feature detection, firmware state for RLC/SMU flows, and hardware sequencing rules outside this header.
- The chunk's macro API is compile-time only; there are no type checks, range checks, or value validators attached to these bitfield definitions.

## Risks And Invariants

- The primary invariant is exact generated bitfield fidelity. Changing a mask or shift can silently program the wrong hardware bits while still compiling.
- Mask/shift pairs must stay synchronized. A correct mask with the wrong shift, or the reverse, corrupts field packing and extraction.
- Reserved and unused masks should not be treated as permission to write arbitrary values; they document bit coverage but callers generally need to preserve reset or hardware-owned values.
- Repeated per-CU and per-shader-stage blocks have highly regular names and layouts. Copy/paste or generator drift in one indexed instance, such as `CGTS_CU<n>_*`, can break only one CU path and be hard to detect from compilation.
- Some fields have names like `TYPE_MASK_MASK`, `QUEUE_MASK_MASK`, and `CU_MASK_MASK` because the hardware field name itself includes `MASK`. These are intentional generated names, not duplicate suffix errors.
- The chunk begins and ends mid-register. Chunk-local pair checks will report incomplete field groups for `RLC_ROM_CNTL` at the start and `SQC_DSM_CNTL` at the end unless cross-chunk continuation is considered.
- The file is not self-sufficient for address computation. Using these constants with the wrong offset header or ASIC generation can target valid-looking but incorrect register fields.
- Direct inclusion appears limited or absent in the sampled source tree; stale generated definitions may remain compile-clean until a platform-specific path includes them.

## Unresolved Cross-Chunk References

- The previous chunk contains the beginning of `RLC_ROM_CNTL`, including the mask for `EFUSE_DISTRIB_EN` and earlier fields.
- The next chunk contains the rest of `SQC_DSM_CNTL` and later SQ/SQC or trailing register-field definitions, plus the eventual header close.
- Register offsets and base addressing are outside this chunk in the matching GFX 8.1 offset header.
- The actual programming sequences for RLC power gating, SPM setup, shader stage programming, trap/debug handling, clock gating, and cache control are outside this header in AMDGPU implementation files and firmware interactions.
- The authoritative generator/source database for these bit layouts is not visible here, so reserved-field intent, legal field value ranges, and hardware sequencing constraints cannot be fully verified from this chunk alone.

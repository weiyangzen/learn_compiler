## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 11.5.0. It defines `*_SHIFT` and `*_MASK` macros for register fields across several graphics-core address blocks. There is no executable logic here; the file is consumed by driver code that needs stable symbolic names for MMIO/register programming, polling, diagnostics, reset paths, and performance/debug counter setup.

Important visible areas:

- `gc_sdma0_*`: SDMA0 F32 control, performance counter selectors/config/results, SDMA0 clock/power overrides.
- `gc_grbmdec`: global graphics register bus manager status/control/error/reset macros, including `GRBM_STATUS`, `GRBM_STATUS2`, `GRBM_STATUS3`, `GRBM_SOFT_RESET`, read/write error decode fields, scratch registers, fence ranges, interrupt controls, and power request controls.
- `gc_cpdec`: command processor debug/status/busy/stall fields for CPC/CPF/CP, ring pointers, queue thresholds, command index/data, ROQ/STQ/MEQ status, instruction pointer dumps, and interrupt debug bits.
- `gc_padec`: primitive assembly/geometry front-end controls, UTCL1 status/control, shader-array disable/configuration, rate control, pipeline control, PA clip/setup status, and FIFO depth fields.
- `gc_sqdec`: shader queue/cache/LDS configuration, SQ/SQC/SP controls, watchpoint registers, indirect index/data access, wave commands, interrupt masking, and clock-gating overrides.
- `gc_shsdec`: shader export/SPI/SX controls, wave lifetime limits/status, active wave counters, trap screen base/mask fields, crawler configuration, and export buffer sizing.
- `gc_tpdec`: texture data/address unit controls/status, scratch registers, anisotropy/determinism/filtering controls, power controls, and TA/TD busy flags.
- `gc_gdsdec`: global data share configuration/status, protection fault decode, VM fault decode, and EDC counters.
- `gc_rbdec`: begins depth-buffer debug register fields; the chunk ends mid-definition.

The naming convention is mechanically regular: `REGISTER__FIELD__SHIFT` gives the bit offset and `REGISTER__FIELD_MASK` gives the masked value in the 32-bit register. Multi-bit fields appear as contiguous masks, while single-bit status/control flags use one-bit masks. Constants use `L` suffixes and are intended for C preprocessor use in low-level kernel code.

Dependencies are implicit rather than expressed in this chunk. Other AMDGPU source files likely include this header together with matching register offset headers for GC 11.5.0, then combine these masks/shifts with register read/write helpers. This file depends on hardware documentation or generator input being correct; driver correctness depends on exact bit positions.

Integration role: this is ABI/binary-tooling-relevant hardware interface metadata. It is part of the contract between the Linux AMDGPU driver and GC 11.5.0 ASIC registers. Consumers can poll busy bits, decode fault/status registers, program clock-gating/debug/performance behavior, reset units, and compose register values without hard-coded magic numbers.

Risks and cautions:

- Any wrong shift/mask silently corrupts register programming or status interpretation.
- Reserved/unused fields are still named in several places; driver code should avoid writing arbitrary values unless hardware documentation requires it.
- Many registers are debug, reset, clock-gating, or performance related; accidental writes can hang graphics, break power behavior, or interfere with profiling.
- Some masks cover high bits such as `0x80000000L`; call sites should use unsigned-width-safe operations to avoid signedness surprises.
- This chunk is partial: it starts inside an existing definition and ends inside `DB_DEBUG`, so include guards, register offsets, and surrounding context are not visible here.

Study notes: read this file alongside the matching `gc_11_5_0_offset.h` or equivalent offset header, then trace call sites that use `REG_SET_FIELD`, `REG_GET_FIELD`, or AMDGPU register helpers. The most useful clusters for driver bring-up/debug are `GRBM_STATUS*`, `GRBM_SOFT_RESET`, `CP_*_STATUS/BUSY/STALL`, `SQ_CMD`, `SQ_WATCH*`, `GDS_*_FAULT`, and SDMA performance counter fields.

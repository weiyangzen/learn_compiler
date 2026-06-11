## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`

This chunk is a generated-style AMD GFX 8.0 shader/register bitfield mask header. It defines C preprocessor constants for 32-bit register field masks and bit shifts, using the naming pattern `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. The visible section is entirely macro data, with no functions, structs, includes, or executable logic.

Important symbol groups:

- `VGT_DEBUG_REG2` through `VGT_DEBUG_REG36`: debug/status bitfields for the VGT pipeline, including hull/local shader activity, FIFO empty/full states, ready-to-receive/read handshakes, geometry shader state, tessellation ring/patch state, stream/output primitive handling, and PA/SPI interface status.
- `VGT_PERFCOUNTER*`, `IA_PERFCOUNTER*`, `WD_PERFCOUNTER*`: performance counter select and counter value fields. Select registers expose `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, `CNTR_MODE`, and `PERF_MODE*`; counter readback registers expose full-width `PERFCOUNTER_LO` and `PERFCOUNTER_HI`.
- `DIDT_*`: Dynamic Inductive Droop/Thermal-style control fields for several GPU blocks: `SQ`, `DB`, `TD`, `TCP`, and `DBR`. These include enable/reset/ref-clock bits, min/max power fields, power delta/interval configuration, OCP max power, per-event weights, stall control, tuning control, and maximum stalls allowed fields.
- Full-width indirect/data fields appear as `DIDT_IND_INDEX__DIDT_IND_INDEX_MASK` and `DIDT_IND_DATA__DIDT_IND_DATA_MASK`.

Dependencies are implicit: consumers must include this header alongside the corresponding register-address header for GFX 8.0. These macros are useful only when paired with MMIO register reads/writes or helper macros that pack/unpack fields using mask and shift constants.

Integration role: this file is ABI-adjacent hardware interface metadata for the AMD DRM driver. It lets driver code configure or inspect exact hardware register bit layouts without embedding numeric constants inline. Any mismatch between these masks and actual ASIC documentation can cause incorrect GPU programming, broken performance counter setup, bad diagnostics, or power-management instability.

Risks and gotchas:

- The chunk begins mid-token with `rim_valid__SHIFT 0x1e`, so earlier context is missing; do not treat the first visible line as a complete macro.
- Some masks use an `L` suffix while most do not. This can affect type width/sign behavior on unusual build targets or in expressions with shifts, though Linux kernel code generally expects 32-bit register values.
- Field names such as `SPARE`, `UNUSED_*`, and internal pipeline signals are hardware-specific and should not be repurposed without documentation.
- Several fields split logical values into high/low parts, such as `DIDT_STALL_DELAY_HI/LO`, `MAX_POWER_DELTA_HI/LO`, and `DIDT_MAX_STALLS_ALLOWED_HI/LO`; users must combine them according to hardware rules not shown in this chunk.
- Repeated register layouts across `SQ`, `DB`, `TD`, `TCP`, and `DBR` invite copy/paste mistakes if edited manually.

Study notes: read this as a bitfield map, not as driver logic. For any field, extract with `(value & MASK) >> SHIFT` and set with `(field << SHIFT) & MASK`. The most relevant conceptual areas in this chunk are VGT debug pipeline state, performance counter selection/readback, and DIDT power/stall tuning controls.

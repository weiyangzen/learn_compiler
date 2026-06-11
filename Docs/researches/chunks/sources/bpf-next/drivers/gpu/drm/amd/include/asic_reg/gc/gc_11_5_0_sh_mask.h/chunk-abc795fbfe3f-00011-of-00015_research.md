## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register field mask header for GC 11.5.0 shader/graphics-core registers. It provides C preprocessor constants for bit shifts and masks, not executable logic. The visible region is organized by hardware `addressBlock` comments and register comments, with each register field exposed as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Important visible areas:

- `CP_GFX_RS64_*`: RS64 command processor/general-purpose state fields, including read/write selectors, stack pointers, data registers, instruction pointers, pending interrupt, DC aperture base/mask/control entries, and `CP_GFX_RS64_INTERRUPT1`.
- `gc_gl1dec`: GL1 arbitration, DRAM burst, GL1 cache control/status, UTCL0 controls/status/retry, and GL1C second-level controls.
- `gc_chdec`: channel/cache arbitration, burst control, client free delay, FGCG overrides, CHC control/status.
- `gc_gl2dec`: GL2 cache controls/status, address-match controls, writeback/invalidate status, compression/metadata controls, line-buffer counters, GL2A arbitration/disable/throttle controls.
- `gc_gl1hdec`: GL1H arbitration and burst control/status.
- `gc_perfddec`: many performance counter data registers, usually `_LO`/`_HI`, with full-width `0xFFFFFFFFL` masks.
- `gc_perfsdec`: performance counter select/control registers, including CP, CPF/CPG/CPC, GRBM, GE, PA, and SPI selection fields. The chunk ends mid-definition at `SPI_PERFCOUNTER0_SELECT__PERF_SEL1_MASK`.

Dependencies are implicit: consumers need matching register address headers and AMDGPU register access helpers/macros elsewhere. This file only defines field encodings; it does not define register offsets, read/write functions, types, or validation helpers.

Integration role: driver code can compose register values by shifting values according to `__SHIFT` and masking with `__MASK`, or decode readback/status values. The constants are ABI/binary-tooling-relevant because they describe hardware register layouts for GC 11.5.0; incorrect values can cause misprogrammed GPU cache, command processor, VM/TLB, or performance-monitor behavior.

Risks and notes:

- The chunk begins and ends inside the file, so include guards, licensing, neighboring defines, and the complete `SPI_PERFCOUNTER0_SELECT` block are not visible.
- Masks use `L` suffix constants; call sites should use appropriate unsigned-width handling to avoid sign/width surprises on unusual build targets.
- Many fields are full-width data/counter fields, while control registers pack multiple small bitfields; callers must clear masked bits before inserting new field values.
- Repeated aperture and perf-counter patterns suggest generated hardware definitions. Manual edits would be high risk; changes should come from the register-generation source, if available.
- Status fields such as `GL1C_STATUS`, `CHC_STATUS`, `GL2C_STATUS`, and UTCL fault/retry bits are useful study anchors for understanding GPU cache stalls, fault detection, and performance diagnostics.

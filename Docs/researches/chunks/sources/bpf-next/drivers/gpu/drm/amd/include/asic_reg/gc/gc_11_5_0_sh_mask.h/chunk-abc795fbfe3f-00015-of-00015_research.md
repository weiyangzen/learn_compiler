## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is the tail of an AMDGPU ASIC register bitfield mask header for GC 11.5.0 shader/graphics-core hardware. It contains only C preprocessor constants, mapping hardware register fields to `__SHIFT` and `_MASK` values for use by low-level driver code when packing, unpacking, polling, or decoding MMIO/indirect register values.

Important symbol groups visible here:

- `HW_LUT_UPDATE_STATUS`: status bits for hardware LUT table update completion and error reporting across tables 1-5.
- `SE_CAC_ID`, `SE_CAC_CNTL`: `secacind` address block fields for CAC block/signal selection and threshold configuration.
- `RTAVFS_REG0` through `RTAVFS_REG194`: `grtavfsind` address block fields for RTAVFS control/status. These cover zone start/stop counters, zone enable masks, VF frequency/voltage pairs, guard-band/PI/binary-search voltage control, PSM measurement controls, CPO start/stop windows, CPO enable masks, ripple counters, target/current frequency overrides, FSM state/debug stop controls, and final readback values.
- `SQ_*`: `sqind` address block fields for shader queue debug and wave state inspection, including wave active/idle slots, mode/status/trap state, GPR/LDS allocation, instruction-buffer counters, program counter, hardware IDs, scheduler mode, TTMP registers, M0, and EXEC masks.
- The file ends with `#endif`, so this chunk is the closing portion of a larger guarded header.

Dependencies are implicit: this header does not include code or types in the visible chunk, but downstream AMDGPU register-access code depends on these names matching companion register-address headers and hardware documentation. The constants use `L`-suffixed 32-bit-looking masks such as `0xFFFFFFFFL`; call sites must combine them with unsigned-width-safe helpers or casts where needed.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. These definitions encode exact register layouts for GC 11.5.0, so they are part of the contract between the DRM AMD driver and the GPU. Debug, power/voltage management, shader wave inspection, and firmware/RLC coordination code may use these masks to avoid hard-coded bit arithmetic.

Risks and study notes:

- Treat values as generated/spec-derived data; hand edits are high risk because one bad shift or mask silently corrupts hardware programming.
- Many `RTAVFS_REG54`-`RTAVFS_REG117` and `RTAVFS_REG122`-`RTAVFS_REG185` entries are repetitive indexed CPO start/stop and ripple-counter layouts. Reviewers should verify generated ranges rather than inspect each line manually.
- Several fields are marked `RESERVED`; driver code should generally preserve reserved bits unless hardware programming guidance says otherwise.
- Field width is inferred from masks, not names. Example: `RTAVFS_REG44__RTAVFSV1_MASK` is 10 bits, while `RTAVFS_REG43__RTAVFSKP*`/`KI*` are 4-bit fields.
- SQ wave fields are diagnostic/debug-sensitive: status, trap, PC, EXEC, TTMP, and allocation masks are useful for wave state dumping but can be architecture-specific and should not be reused across GC versions without matching headers.

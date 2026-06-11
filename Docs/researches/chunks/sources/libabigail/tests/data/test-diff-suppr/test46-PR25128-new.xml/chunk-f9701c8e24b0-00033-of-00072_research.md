## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is a generated ABIXML-style ABI snapshot, not hand-written implementation code. It records 64-bit C89 ABI information for kernel-related compilation units under `/ws/android/kernel/aosp/common-mainline/common/...`, including struct layouts, enum values, pointer/type aliases, exported variables, and exported function signatures. From the filename, this is the “new” side of a libabigail diff/suppression test fixture for PR25128.

Important visible configuration and structure:
- Repeated `<abi-instr version='1.0' address-size='64' ... language='LANG_C89'>` blocks group declarations by source file.
- Type identity is encoded through `type-id-*` references; many referenced primitive/common types are outside this chunk.
- Layout-sensitive records include explicit `size-in-bits` and `layout-offset-in-bits`.
- Exported symbols are tied to ELF ABI by `elf-symbol-id`, `mangled-name`, `visibility`, and `binding`.

Major visible ABI areas:
- Framebuffer/backlight ABI:
  - Structs: `fb_var_screeninfo`, `fb_fix_screeninfo`, `fb_monspecs`, `fb_chroma`, `fb_videomode`, `fb_pixmap`, `fb_cmap`, `fb_ops`, `fb_fillrect`, `fb_copyarea`, `fb_image`, `fb_cursor`, `fbcurpos`, `fb_blit_caps`, `apertures_struct`, `aperture`.
  - Enum: `backlight_update_reason` with `BACKLIGHT_UPDATE_HOTKEY` and `BACKLIGHT_UPDATE_SYSFS`.
  - Functions: `backlight_device_register`, `backlight_device_set_brightness`, `backlight_force_update`, notifier registration, devm-managed backlight APIs, and OF backlight lookup helpers.
  - Global: `fb_mode_option`; function `fb_get_options`.

- AMBA bus ABI:
  - Structs: `amba_driver`, `amba_device`, `amba_cs_uci_id`, `amba_id`.
  - Global: `amba_bustype`.
  - Functions cover driver registration, device allocation/add/register/unregister, region request/release, and AMBA device lookup.

- Clock framework ABI:
  - Resource-managed clock APIs in `clk-devres.c`: `devm_clk_get`, optional/bulk variants, `devm_clk_put`, `devm_get_clk_from_child`.
  - Bulk clock APIs in `clk-bulk.c`: get/put all, prepare/unprepare, enable/disable.
  - Clock lookup/dev APIs in `clkdev.c`: `clk_get`, `clk_put`, `clkdev_add/drop`, alias creation, clkdev registration, devm-managed clkdev helpers.
  - Core clock APIs in `clk.c`: clock name/hw/parent/rate/flags accessors, prepare/enable/disable, rate setting/ranges/exclusive rate, parent setting, phase/duty cycle, register/unregister, notifier APIs, and OF provider/get helpers.
  - Common clock component ops and constructors:
    - Divider: `clk_divider_ops`, `clk_divider_ro_ops`, divider calculation helpers, register/unregister functions.
    - Fixed factor/rate: `clk_fixed_factor_ops`, `clk_fixed_rate_ops`, registration/unregistration APIs.
    - Gate: `clk_gate_ops`, `clk_gate_is_enabled`, gate registration APIs.
    - Mux: `clk_mux_ops`, `clk_mux_ro_ops`, mux value/index conversion and registration APIs.
    - Fractional divider and GPIO clocks: ops globals plus registration APIs.
  - Shared structs include `clk_bulk_data`, `clk_lookup`, `clk_hw`, `clk_init_data`, `clk_ops`, `clk_rate_request`, `clk_duty`, `clk_parent_data`, and `clk_parent_map`.

- Hisilicon clock support begins near the end of the chunk:
  - Structs: `hisi_clock_data`, `clk_onecell_data`, `platform_device`, `platform_device_id`, `hisi_fixed_rate_clock`, `hisi_fixed_factor_clock`, `hisi_mux_clock`, `hisi_phase_clock`, `hisi_divider_clock`, `hisi_gate_clock`.
  - Functions visible so far: `hisi_clk_alloc`, `hisi_clk_init`, fixed-rate/fixed-factor/mux registration entry points. The final `hisi_clk_register_mux` declaration is truncated by the chunk boundary.

Dependencies are represented mostly as referenced kernel headers and cross-linked `type-id` nodes. The ABI relies heavily on Linux device model types, OF/device-tree types, notifier blocks, platform devices, resources, clocks, framebuffer UAPI structs, and function-pointer operation tables.

Risks and study notes:
- This is layout-sensitive test data: changing offsets, sizes, function signatures, symbol names, or type IDs can change diff results.
- Many type IDs referenced here are defined outside the chunk, so local interpretation is incomplete.
- Some declarations are intentionally opaque or declaration-only, such as `clk`, `clk_core`, `device`, and `mfd_cell`.
- Treat edits as generated-fixture edits: use XML-aware tooling or regenerate from the intended ABI source when possible.
- The unusual `fb_monspecs` `gtf` offset shown as `15` bits is worth checking against the full file before assuming it is meaningful or erroneous.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_hdmi_state_helper_test.c`
- Purpose: comprehensive KUnit coverage for HDMI connector state helpers, especially `drm_atomic_helper_connector_hdmi_check()`, reset defaults, mode filtering, TMDS/bpc/format selection, and infoframe programming behavior.
- Important symbols: `drm_atomic_helper_connector_hdmi_priv` is the test harness container; `__connector_hdmi_init()` builds a minimal DRM pipeline with plane/CRTC/encoder/connector; `dummy_connector_get_modes()` injects EDID-backed modes; `test_encoder_atomic_enable()` exercises `drm_atomic_helper_connector_hdmi_update_infoframes()`.
- HDMI behavior knobs: `dummy_connector_hdmi_funcs` accepts infoframes; `reject_connector_hdmi_funcs` and `reject_100mhz_connector_hdmi_funcs` force `.tmds_char_rate_valid()` failures; AVI/HDR/audio rejection helpers validate per-infoframe failure handling.
- Dependencies: core DRM atomic helpers, EDID parsing (`drm_edid_*`), HDMI helper/state helper APIs, KUnit helpers from `drm_kunit_helpers.*`, and canned EDIDs from `drm_kunit_edid.h`.
- Integration role: acts as an executable spec for how connector state fields such as `broadcast_rgb`, `output_bpc`, `output_format`, `tmds_char_rate`, and HDR/audio infoframe state should be derived during atomic check/commit.
- Risks and edge cases covered: repeated `-EDEADLK` retry loops; mode-change triggering on property changes; fallback ordering between RGB/YUV420/YUV422 and 8/10/12 bpc; DVI-vs-HDMI behavior; VIC-1 special casing; infoframe failures only surfacing during commit paths. Study note: this file encodes expected policy decisions more clearly than comments in helper code likely do.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_kunit_edid.h`
- Purpose: static EDID fixtures for DRM KUnit tests, with embedded `edid-decode` annotations documenting intended capabilities and deliberate invalid cases.
- Important symbols: arrays such as `test_edid_dvi_1080p`, `test_edid_hdmi_1080p_rgb_max_100mhz`, `..._max_200mhz`, `..._hdr`, `..._rgb_yuv_dc_max_200mhz`, `..._4k_yuv420_dc_max_200mhz`, and `..._4k_rgb_yuv420_dc_max_340mhz`.
- Configuration encoded in data: HDMI vs DVI identity, max TMDS clock, deep-color support, YCbCr 4:2:0 capability, HDR static metadata blocks, and preferred/native modes.
- Dependencies: consumed by HDMI/helper tests through `drm_edid_alloc()`, `drm_edid_connector_update()`, and mode filtering logic.
- Integration role: gives deterministic mode lists and display capabilities without external hardware; the broken 100 MHz EDID explicitly tests rejection paths against inconsistent source data.
- Risks/study notes: tests rely on byte-accurate EDID semantics, so modifying arrays can silently invalidate multiple expectations; the comments are effectively the source-of-truth mapping between raw bytes and what helper code is expected to infer.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_kunit_helpers.c`
- Purpose: reusable infrastructure for DRM KUnit tests: mock device allocation, DRM device creation, atomic-state lifecycle management, simple plane/CRTC creation, CRTC-connector enabling, and CEA VIC mode allocation.
- Important symbols: `drm_kunit_helper_alloc_device()`, `__drm_kunit_helper_alloc_drm_device_with_driver()`, `drm_kunit_helper_atomic_state_alloc()`, `drm_kunit_helper_create_primary_plane()`, `drm_kunit_helper_create_crtc()`, `drm_kunit_helper_enable_crtc_connector()`, `drm_kunit_display_mode_from_cea_vic()`.
- Dependencies: KUnit device/resource APIs, DRM managed allocation (`__devm_drm_dev_alloc`, `drmm_*`), DRM atomic helpers, mode helpers, and format constants.
- Integration role: normalizes minimal but valid DRM object graphs so individual tests can focus on behavior instead of setup boilerplate; exported GPL symbols imply other DRM test units link against it.
- Risks: `drm_kunit_helper_create_primary_plane()` ignores the `modifiers` parameter and always passes `default_plane_modifiers`, which is fine for current tests but surprising API behavior; helper commits can return `-EDEADLK`, so callers must restart whole atomic sequences.
- Study note: this file is the backbone for most tests in this subset; understanding its defaults explains why many tests omit explicit plane/crtc callbacks.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_managed_test.c`
- Purpose: verifies DRM managed-resource action semantics, specifically explicit release via `drmm_release_action()` and automatic execution on device teardown.
- Important symbols: `managed_test_priv`, `drm_action()` completion callback, `drm_test_managed_release_action()`, `drm_test_managed_run_action()`, `drm_managed_test_init()`.
- Dependencies: DRM managed actions (`drmm_add_action_or_reset`, `drmm_release_action`), DRM device registration, KUnit helpers for mock device/DRM device creation, wait queues/timeouts.
- Integration role: checks that drmm-managed cleanup hooks behave predictably around device register/unregister lifecycles, which matters for drivers relying on deferred teardown ordering.
- Risks: asynchronous verification uses a short `TEST_TIMEOUT_MS`; failures may indicate ordering/regression issues in managed cleanup rather than business logic bugs in the tests themselves.
- Study note: the init comment explains an important lifetime rule: the test-private struct must outlive both parent device and `drm_device` to observe post-release callback effects.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_mm_test.c`
- Purpose: sanity coverage for the `drm_mm` range allocator, focusing on initialization, hole accounting, reservation, alignment, simple insertion modes, and debug printing.
- Important symbols: `assert_no_holes()`, `assert_one_hole()`, `assert_node()`, `expect_insert()`, `drm_test_mm_align_pot()`, and the basic tests `drm_test_mm_init/debug/align32/align64/lowest/highest`.
- Dependencies: `drm_mm` APIs, KUnit assertions, generic kernel allocators/random headers, and DRM debug printer support.
- Integration role: validates core invariants that higher-level GEM/VRAM allocators depend on, especially hole tracking and alignment behavior across large address ranges.
- Risks: coverage is intentionally shallow relative to the full allocator surface; it does not exercise eviction, coloring conflicts, fragmentation stress, or randomized workloads despite enum entries hinting at richer modes.
- Study note: the tests read like invariant checks for list/hole bookkeeping rather than policy validation; they are useful for understanding expected `drm_mm` state transitions after reserve/remove operations.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_modes_test.c`
- Purpose: KUnit validation of analog TV mode generation helpers for NTSC, PAL, and monochrome variants.
- Important symbols: `drm_test_modes_init()`, `drm_test_modes_analog_tv_*()`, and direct comparisons between generic `drm_analog_tv_mode()` and convenience wrappers `drm_mode_analog_ntsc_480i()` / `drm_mode_analog_pal_576i()`.
- Dependencies: DRM mode creation APIs, KUnit helpers for device/DRM setup, and `HZ_PER_KHZ` unit conversion.
- Integration role: ensures helper-generated timings match BT.601-derived expectations for hsync/htotal/vtotal and confirms wrapper helpers remain in sync with the generic builder.
- Risks: assertions are targeted to a few timing fields, so regressions in less-visible flags or metadata could pass unnoticed.
- Study note: comments explain the timing math behind line duration and make this file a good entry point for understanding how analog TV timings are derived in DRM.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_panic_test.c`
- Purpose: parameterized tests for panic-screen rendering paths across formats, dimensions, and framebuffer backends.
- Important symbols: `drm_test_mode`, `DRM_TEST_MODE_LIST`, `drm_test_panic_screen_user_map()`, `..._page()`, `..._set_pixel()`, and `drm_test_panic_set_pixel()`.
- Dependencies: `drm_panic.h` drawing entry points (`draw_panic_screen_user/kmsg/qr_code`), framebuffer format info, vmalloc/page-backed buffers, and optional `CONFIG_DRM_PANIC_SCREEN_QR_CODE`.
- Integration role: checks that panic rendering fully overwrites buffers and respects bounds whether the scanout buffer is memory-mapped, page-array-backed, or callback-driven.
- Risks: byte-level color validation only applies when panic colors are at default Kconfig values; otherwise tests merely verify writes occurred. The `set_pixel` path checks bounds but not actual pixel contents.
- Study note: the test matrix is generated by macros, so adding a new panic screen or format should be done through the mode list to preserve coverage symmetry.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_plane_helper_test.c`
- Purpose: focused validation of `drm_atomic_helper_check_plane_state()` for clipping, rotation/reflection, positioning, scaling limits, and rounding behavior.
- Important symbols: fixed `crtc_state`, parameter struct `drm_check_plane_state_test`, `drm_plane_helper_init()`, `check_src_eq()`, `check_crtc_eq()`, and paired valid/invalid parameterized test sets.
- Dependencies: DRM atomic helper plane-state validation, rectangle helpers, framebuffer dimensions, and KUnit parameter infrastructure.
- Integration role: executable documentation for how source and destination rectangles are clipped and transformed into `plane_state->src` and `plane_state->dst`.
- Risks: harness uses synthetic `ZERO_SIZE_PTR` placeholders for plane/crtc links and a simple framebuffer, so only pure geometry validation is covered, not full driver integration constraints.
- Study note: the rounding cases are especially valuable because they capture fixed-point corner cases that are easy to regress when changing scaling math.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_probe_helper_test.c`
- Purpose: tests TV-mode enumeration logic in `drm_connector_helper_tv_get_modes()` under varying supported mode bitmasks, defaults, and command-line overrides.
- Important symbols: `drm_probe_helper_test_priv`, `drm_probe_helper_test_init()`, `drm_connector_helper_tv_get_modes_test` parameter schema, and `drm_test_connector_helper_tv_get_modes_check()`.
- Dependencies: connector initialization/reset helpers, TV property creation (`drm_mode_create_tv_properties`), connector property attachment, command-line mode state, and analog mode helper functions.
- Integration role: verifies that probed mode ordering and `DRM_MODE_TYPE_PREFERRED` selection align with connector property defaults or explicit cmdline overrides.
- Risks: only PAL/NTSC cases are modeled; broader TV-mode sets or invalid property combinations are not exercised.
- Study note: the test shows that helper output is both mode-list content and preferred-order policy, not just a count of generated modes.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_rect_test.c`
- Purpose: broad unit coverage for DRM rectangle utilities: scaled clipping, intersection, scale-factor calculation, and rotation/inverse rotation.
- Important symbols: `drm_test_rect_clip_scaled_*`, parameterized `drm_rect_intersect_cases`, `drm_rect_scale_cases`, `drm_rect_rotate_cases`, and comparison helper `drm_rect_compare()`.
- Dependencies: `drm_rect.h`, rotation flags from `drm_mode.h`, KUnit params, and errno/string helpers.
- Integration role: protects low-level geometry math heavily reused by atomic plane composition and clipping code.
- Risks: tests emphasize correctness around signed/unsigned and divide-by-zero hazards, but do not benchmark or fuzz large/randomized coordinate spaces.
- Study note: the intersect cases intentionally include non-visible and negative-width/height results, which clarifies that some helpers preserve arithmetic intersection even when visibility is false.

## `sources/bpf-next/drivers/gpu/drm/tests/drm_sysfb_modeset_test.c`
- Purpose: validates `drm_sysfb_build_fourcc_list()` behavior for native sysfb format lists.
- Important symbols: `sysfb_build_fourcc_list_case`, the parameter table covering empty/native/duplicate/alpha/random cases, and `drm_test_sysfb_build_fourcc_list()`.
- Dependencies: DRM fourcc constants, sysfb helper API from `../sysfb/drm_sysfb_helper.h`, and mock DRM device allocation.
- Integration role: ensures sysfb mode-setting fallback exposes a deduplicated, alpha-stripped format list and always includes `DRM_FORMAT_XRGB8888` when appropriate.
- Risks: `KUNIT_EXPECT_MEMEQ(..., TEST_BUF_SIZE)` compares a fixed byte count rather than `expected_fourccs_size * sizeof(u32)`, so the check relies on zero-initialized trailing storage and matching buffer size conventions.
- Study note: the cases document an implicit ABI rule: alpha-carrying native formats are advertised to DRM clients as opaque equivalents for sysfb handoff.

## `sources/bpf-next/drivers/gpu/drm/tidss/Kconfig`
- Purpose: Kconfig entry for the TI Display SubSystem DRM driver.
- Important configuration: `config DRM_TIDSS` is tristate; depends on `DRM && OF` and architecture `ARM || ARM64 || COMPILE_TEST`; selects `DRM_CLIENT_SELECTION`, `DRM_KMS_HELPER`, `DRM_DISPLAY_HELPER`, `DRM_BRIDGE_CONNECTOR`, and `DRM_GEM_DMA_HELPER`.
- Integration role: gates build inclusion of the TI Keystone/AM65x/J721E display driver stack and pulls in the helper subsystems it assumes at compile time.
- Risks: no finer-grained SoC feature switches are visible here, so feature differentiation appears deferred to runtime/other source files.
- Study note: `COMPILE_TEST` support is useful for non-ARM build coverage even though runtime deployment is TI SoC-specific.

## `sources/bpf-next/drivers/gpu/drm/tidss/Makefile`
- Purpose: object list for the `tidss` DRM driver.
- Important symbols/configuration: `tidss-y` aggregates `tidss_crtc.o`, `tidss_drv.o`, `tidss_encoder.o`, `tidss_kms.o`, `tidss_irq.o`, `tidss_plane.o`, `tidss_scale_coefs.o`, `tidss_dispc.o`, and `tidss_oldi.o`; `obj-$(CONFIG_DRM_TIDSS) += tidss.o`.
- Integration role: shows the driver is built as a composite object with separate CRTC/plane/encoder/KMS/IRQ/DISPC blocks.
- Risks/study notes: no conditional sub-object selection is present here, so optional hardware feature specialization likely happens inside code paths rather than build-time splits.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_crtc.c`
- Purpose: TIDSS CRTC implementation handling atomic check/flush/enable/disable, vblank lifecycle, page-flip completion, IRQ callbacks, state duplication/reset, and CRTC creation.
- Important symbols: `tidss_crtc_finish_page_flip()` defers event completion until GO is no longer busy; IRQ entry points `tidss_crtc_vblank_irq()`, `tidss_crtc_framedone_irq()`, `tidss_crtc_error_irq()`; helper ops `tidss_crtc_atomic_check/flush/enable/disable`; factory `tidss_crtc_create()`.
- Dependencies: generic DRM atomic/vblank/color-management APIs plus TIDSS-local hardware abstractions `dispc_*`, `tidss_irq_*`, `tidss_runtime_get/put`, and plane helpers. The code assumes a DISPC videoport model with GO bits, framedone completion, and overlay layers.
- Integration role: translates DRM atomic state into DISPC programming order. `atomic_check` validates mode/bus limits; `atomic_flush` updates VP state and latches pending page-flip events; `atomic_enable/disable` sequence clocks, overlays, interrupts, and runtime PM; `tidss_crtc_position_planes()` maps normalized zpos to hardware layers.
- Risks: `atomic_enable()` returns early on clock failures after `tidss_runtime_get()` without obvious matching `tidss_runtime_put()`, which is a potential runtime-PM leak in visible code. Event handling depends on tight GO/vblank timing and lock discipline; bugs here can lose or duplicate flip events. `atomic_disable()` waits up to 500 ms for framedone and logs but continues on timeout.
- Study note: this file is the key bridge between DRM atomic semantics and TI videoport hardware behavior. The comments around GO-bit timing and forced layer disablement explain several hardware-specific race/workaround assumptions.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_crtc.h`
- Purpose: public local definitions for the TIDSS CRTC object and extended CRTC state.
- Important symbols: `struct tidss_crtc` wraps `struct drm_crtc` with `hw_videoport`, pending flip `event`, and `framedone_completion`; `struct tidss_crtc_state` extends `drm_crtc_state` with `plane_pos_changed`, `bus_format`, and `bus_flags`; conversion macros `to_tidss_crtc()` and `to_tidss_crtc_state()`.
- Dependencies: DRM CRTC core types and kernel completion/wait primitives.
- Integration role: shared contract between `tidss_crtc.c` and other TIDSS components that need per-CRTC hardware routing or extra atomic-state metadata.
- Risks/study notes: the “must be first” comment on `tidss_crtc_state.base` is ABI-critical for container casting; any reordering would break state helper assumptions.

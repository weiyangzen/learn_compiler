## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_params.c`
- Purpose: owns the live module-parameter storage for display-specific `i915` knobs, registers those parameters with the kernel module system, and provides dump/copy/free helpers for the parameter struct.
- Important symbols: `intel_display_modparams` is the single static backing store; `intel_display_param_named()` vs `_unsafe()` decide which kernel module-param API is used; `intel_display_params_dump()`, `intel_display_params_copy()`, and `intel_display_params_free()` are the public lifecycle helpers.
- Configuration pattern: defaults come from `INTEL_DISPLAY_PARAMS_FOR_EACH()` in the header, so declaration, initialization, dump, copy, and free logic all expand from the same X-macro source. The file-level comment enforces the policy that sysfs perms should normally stay `0400`, with runtime mutation expected via debugfs instead.
- Dependencies: Linux module-param APIs, `kstrdup`/`kfree`, `drm_printer`, and C11 `_Generic` dispatch for type-specific print/dup/free helpers.
- Integration role: `intel_power_domains_init()` in `intel_display_power.c` consumes values from `display->params` such as `disable_power_well` and `enable_dc`; this file is where those values originate and where string params get safely duplicated into per-device copies.
- Risks: the parameter inventory is duplicated across module-param declarations here and the X-macro list in the header; mismatches would be subtle. `intel_display_params_copy()` uses `GFP_ATOMIC` for string duplication, so allocation failures are not surfaced and could silently yield `NULL` members.
- Study notes: treat this as the “materialization” layer for the declarative list in the header; the `_Generic` helpers are the key reason the X-macro can drive multiple operations without hand-written per-field code.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_params.h`
- Purpose: declarative schema for all display module parameters and the compact API for dumping/copying/freeing them.
- Important symbols: `INTEL_DISPLAY_PARAMS_FOR_EACH(param)` is the central X-macro list; `struct intel_display_params` is generated from it; exported helpers are `intel_display_params_dump()`, `intel_display_params_copy()`, `intel_display_params_free()`.
- Configuration content: the list records type, name, default value, and intended debugfs mode. Notable knobs visible here include power-state control (`enable_dc`, `disable_power_well`), PSR/fbc toggles, DMC/firmware paths, MST, DPCD backlight, and test-only flags.
- Dependencies: only `linux/types.h` and forward declaration of `struct drm_printer`; most behavior is implemented in the `.c`.
- Integration role: this header is the contract shared by module-param registration code and the broader display stack that reads `display->params`.
- Risks: the trailing backslash at the end of the macro list means edits must be careful; the comment explicitly says debugfs mode `0` suppresses debugfs file creation, so consumers rely on that convention even though enforcement is elsewhere.
- Study notes: if a new parameter is added, this is the first place to inspect; the X-macro is the source of truth for defaults and field layout.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power.c`
- Purpose: top-level display power-domain manager. It tracks logical domain refcounts, translates them into power-well operations, manages async deferred puts, computes allowed DC states from platform + params, and runs platform-specific init/suspend/resume sequences.
- Important symbols: `intel_display_power_get()/put()/get_if_enabled()`, `__intel_display_power_put_async()`, `intel_power_domains_init()/enable()/disable()/suspend()/resume()`, `intel_display_power_set_target_dc_state()`, `intel_display_power_ddi_*_domain()` and AUX-domain mapping helpers.
- Core data flow: callers take a runtime-PM wakeref, then `__intel_display_power_get_domain()` walks all wells covering a logical domain with `for_each_power_domain_well()`. Release is symmetric, with optional delayed disable via `async_put_work`, `async_put_domains[]`, and `async_put_wakeref`.
- Concurrency/dependencies: nearly all mutable domain state is protected by `power_domains->lock`. The file depends heavily on `intel_display_power_well.*`, runtime PM (`intel_display_rpm_*`), platform helpers (`intel_cdclk`, `intel_dmc`, `intel_combo_phy`, `intel_parent`, etc.), and register accessors.
- Platform integration: `intel_power_domains_init_hw()` dispatches to `icl_display_core_init()`, `bxt_display_core_init()`, `skl_display_core_init()`, or older platform paths. The later file-local tables map ports/AUX channels to logical power domains for different display generations.
- Configuration role: `display->params.disable_power_well` is sanitized into a boolean, and `display->params.enable_dc` feeds `get_allowed_dc_mask()`, which constrains deep display C-state policy.
- Risks: async put state is nontrivial; correctness relies on the two pending masks staying disjoint and matching `domain_use_count[]`. Multiple comments note races and firmware-controlled behavior, especially around DC states, DBUF, DMC, and Type-C cold exits. Many paths silently assume platform tables and `lookup_power_well()` return valid wells.
- Study notes: read in layers: first `intel_display_power_get/put`, then async put machinery, then init/suspend/resume, then the port/AUX mapping helpers at the bottom. The debug-runtime-PM blocks are valuable because they encode intended invariants.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power.h`
- Purpose: public interface and core types for display power-domain management.
- Important symbols: `enum intel_display_power_domain` defines the logical domains; `struct i915_power_domains` holds runtime state; `struct intel_display_power_domain_set` supports batched acquisition/release; `INTEL_WAKEREF_DEF` is the unchecked placeholder wakeref.
- API surface: initialization/lifecycle (`intel_power_domains_*`), domain acquisition/release (`intel_display_power_get*`, `intel_display_power_put*`, async flush), debug dump, platform port/AUX-to-domain mapping, and DBUF slice update.
- Compile-time behavior: `CONFIG_DRM_I915_DEBUG_RUNTIME_PM` changes the release API. With debug enabled, true tracked wakerefs are required; otherwise `intel_display_power_put()` is an inline wrapper over `intel_display_power_put_unchecked()`.
- Convenience macros: `POWER_DOMAIN_PIPE`, `POWER_DOMAIN_TRANSCODER`, `for_each_power_domain`, and RAII-style `with_intel_display_power*` macros.
- Dependencies: Linux mutex/workqueue, forward declarations for display types, and the power-well layer via later includes in implementation files.
- Integration role: this header is the main contract consumed by display feature code that needs safe register access under power gating.
- Risks: the enum ordering is semantically significant; the comment explicitly requires pipe/transcoder/port domain instances to stay consecutive so arithmetic mapping macros remain valid.
- Study notes: the header explains the abstraction boundary well: logical domains here, concrete wells in `intel_display_power_well.h`, and platform mappings in `intel_display_power_map.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power_map.c`
- Purpose: declarative platform map from logical display power domains to concrete power-well descriptors/instances, plus runtime construction of the per-device `power_wells[]` array.
- Important symbols: macro DSL `I915_PW_DOMAINS`, `I915_DECL_PW_DOMAINS`, `I915_PW_INSTANCES`, `I915_PW`; platform descriptor lists like `skl_power_wells[]`, `tgl_power_wells[]`, `xelpd_power_wells[]`; builder functions `__set_power_wells()` and `intel_display_power_map_init()`.
- Structure: most of the file is static data. Each platform family declares domain lists, then power-well descriptors referencing ops from `intel_display_power_well.c`, request/status indices, IDs, fuse flags, IRQ-pipe masks, and special flags such as `is_tc_tbt` or `fixed_enable_delay`.
- Dependencies: includes the power-well interface/types, display platform detection macros (`DISPLAY_VER`, `DISPLAY_VERx100`, platform flags), and `kzalloc_objs`.
- Integration role: `intel_power_domains_init()` calls `intel_display_power_map_init()`, which selects one platform descriptor set and materializes `power_domains->power_wells`; later get/put code depends on the resulting domain bitmaps and ordering.
- Runtime logic: `init_power_well_domains()` expands a domain list into a bitmap, with a zero-length list meaning “all domains” and `NULL` meaning “none.” `__set_power_wells()` also validates duplicate `i915_power_well_id` use via a local bitmask.
- Risks: ordering is critical. The file comment notes enable order is low-to-high index and disable order reverses it, so platform lists encode dependency order implicitly. Data errors here would corrupt the whole refcount/power sequencing model.
- Study notes: this is best read as platform data, not algorithms. Focus on how a given generation groups domains into PW_2/PW_3/etc. and which instances receive unique IDs for direct lookup.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power_map.h`
- Purpose: minimal declaration header for the power-domain-to-power-well map initializer/cleanup.
- Important symbols: `intel_display_power_map_init()` and `intel_display_power_map_cleanup()`.
- Dependencies: only forward declaration of `struct i915_power_domains`.
- Integration role: separates the platform mapping construction logic from the higher-level domain manager in `intel_display_power.c`.
- Risks: none in this file itself; it is a thin API boundary.
- Study notes: useful mainly to locate where `power_domains->power_wells` is populated and freed.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power_well.c`
- Purpose: concrete implementation of power-well operations across generations. It handles enable/disable/sync/is-enabled behavior, DC-state transitions tied to the `DC_off` well, AUX/DDI special cases, Valleyview/Cherryview PUNIT/DPIO flows, and exported ops tables.
- Important symbols: generic helpers `lookup_power_well()`, `intel_power_well_get()/put()/sync_hw()`, `intel_power_well_is_enabled*()`. Platform ops implementations include `hsw_power_well_*`, `gen9_dc_off_power_well_*`, `icl_aux_power_well_*`, `xelpdp_aux_power_well_*`, `xe2lpd_pica_power_well_*`, `vlv_*`, `chv_*`. DC-state APIs exported from here include `gen9_set_dc_state()`, `gen9_enable_dc5()`, `skl_enable_dc6()`, `bxt_enable_dc9()`, `gen9_disable_dc_states()`.
- Dependencies: deep coupling to MMIO/register definitions, runtime PM assumptions, DMC/DMC wakelock helpers, IRQ/hotplug/PHY code, pcode interfaces, PUNIT sideband access, and platform workarounds.
- Integration role: descriptor data in `intel_display_power_map.c` points at the ops tables defined here; `intel_display_power.c` uses the generic get/put functions and some exported DC-state helpers.
- Behavior highlights: Haswell-style wells use request/state registers and may be influenced by BIOS/KVMR/debug/DMC requesters. ICL/TGL AUX wells have complex combo-PHY vs Type-C vs Thunderbolt logic. DC-off well enable/disable is inverted relative to deep power states: enabling the well disables deep DC states so registers/resources are usable.
- Risks: hardware sequencing is fragile and full of platform-specific caveats. The code contains many assertions, polling timeouts, and workaround hooks, which is a strong signal that ordering mistakes can hang hardware or leave state mismatched. `lookup_power_well()` intentionally degrades to “warn and return first well,” which avoids crashes but can mask upstream mapping bugs.
- Study notes: split reading by abstraction: generic well helpers first, Haswell request-bit model second, DC-state control third, then older VLV/CHV paths and newer AUX/PICA paths. The exported `const struct i915_power_well_ops` objects at the end summarize which implementation each platform mapping uses.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power_well.h`
- Purpose: type definitions and public API for concrete power wells, including iteration macros, well IDs, instance/descriptor metadata, and exported well/DC helper functions.
- Important symbols: `enum i915_power_well_id`, `struct i915_power_well_instance`, `struct i915_power_well_desc`, `struct i915_power_well`, `for_each_power_well`, `for_each_power_well_reverse`, plus exported ops-table declarations.
- Metadata model: an instance gives a name, a domain-list pointer, optional unique ID, and a per-platform payload union (`vlv.idx`, `bxt.phy`, `hsw.idx`, `xelpdp.aux_ch`). A descriptor attaches shared ops and flags such as `always_on`, `has_fuses`, `fixed_enable_delay`, `is_tc_tbt`, and `irq_pipe_mask`.
- Dependencies: builds on `intel_display_power.h` for domain bitmaps and on `intel_dpio_phy.h` for Cherryview helpers.
- Integration role: this header is the bridge between the logical power-domain layer and the platform descriptor/ops layers.
- Risks: `for_each_power_well_reverse` performs pointer arithmetic against the start of the array; it assumes `power_well_count > 0` and conventional signed pointer-difference behavior, so callers must avoid empty arrays. Unique IDs are only required for directly looked-up wells; others should stay `DISP_PW_ID_NONE`.
- Study notes: the comments explain the intended separation between directly addressable wells and purely domain-managed wells. When reading `intel_display_power_map.c`, this header defines what each static initializer field means.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_reg_defs.h`
- Purpose: small helper header that standardizes display MMIO register address construction across pipes, planes, transcoders, ports, PLLs, and PHYs.
- Important symbols: `_PIPE`, `_PLANE`, `_TRANS`, `_PORT`, `_PLL`, `_PHY`; `_MMIO_*` wrappers; `_MMIO_BASE_PIPE3`, `_MMIO_BASE_PORT3`; device-info-based helpers `_MMIO_PIPE2`, `_MMIO_TRANS2`, `_MMIO_CURSOR2`.
- Dependencies: `i915_reg_defs.h` for `_MMIO`, `_PICK_EVEN`, `_PICK_EVEN_2RANGES`, and the register type macros; indirect dependence on `INTEL_DISPLAY_DEVICE_*_OFFSET()` helpers supplied elsewhere.
- Integration role: this header is low-level infrastructure used by register-definition headers and any code that needs generation-aware register address derivation without hardcoding offsets.
- Risks: these macros encode address arithmetic only; misuse with the wrong enum/base/register constant would compile cleanly and generate wrong MMIO addresses. The helper names imply shape assumptions like even spacing or 2-range layouts.
- Study notes: this file is foundational but intentionally thin. Read it together with `i915_reg_defs.h` and the register headers that instantiate these macros to understand actual register layouts.

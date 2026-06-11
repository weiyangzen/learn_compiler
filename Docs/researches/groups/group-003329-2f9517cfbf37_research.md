## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/rmgr/src/rmgr_vbuf.c`

Purpose: host-side video-buffer resource manager with reference counting, optional copy-on-write, and optional recycling of HMM-backed buffers.

- Important symbols/configuration:
  - `NUM_HANDLES` and static `handle_table[]` form a fixed global handle registry.
  - Pools:
    - `refpool`: plain refcounted sharing.
    - `writepool`: `copy_on_write = true`.
    - `hmmbufferpool`: `copy_on_write = true`, `recycle = true`, `size = 32`.
  - Exported globals `vbuf_ref`, `vbuf_write`, `hmm_buffer_pool` expose those pools to other code.
  - `ia_css_rmgr_refcount_retain_vbuf()` moves first-use handles into `handle_table` and increments `count`.
  - `ia_css_rmgr_acq_vbuf()` implements copy-on-write: shared buffers are released and replaced with a recycled or newly allocated HMM buffer.
  - `ia_css_rmgr_rel_vbuf()` frees or recycles when refcount reaches 1, then drops the final reference.

- Dependencies:
  - HMM allocator API: `hmm_alloc()`, `hmm_free()`.
  - Kernel allocation helpers: `kvmalloc()`, `kvfree()`, `GFP_KERNEL`.
  - AtomISP types and logging/assert infrastructure from `ia_css_rmgr.h`, `type_support.h`, `assert_support.h`, `ia_css_debug.h`.

- Integration role:
  - Central ownership layer between higher-level ISP runtime code and raw HMM memory.
  - Lets clients choose sharing semantics via different pools without duplicating lifetime logic.

- Risks:
  - Global `handle_table` and pools are unsynchronized; concurrent callers would race.
  - `ia_css_rmgr_init_vbuf()` always resets the global handle table, even when initializing just one pool.
  - `rmgr_push_handle()` asserts pool space; recycling exhaustion is a hard failure in assert-enabled builds.
  - `rmgr_pop_handle()` matches only on `size`, so recycled buffers are interchangeable solely by size.
  - `ia_css_rmgr_rel_vbuf()` sets `*handle = NULL` after `ia_css_rmgr_refcount_release_vbuf()` already may null it; harmless but redundant.
  - Error path on handle-table exhaustion logs and returns without preserving a managed handle.

- Study notes:
  - Read as two layers: handle metadata management (`retain/release`) and pool policy (`acq/rel`, recycle push/pop).
  - The temporary stack handle `h` in `ia_css_rmgr_acq_vbuf()` is only a carrier for `size` until `retain` installs a real table-backed handle.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/spctrl/interface/ia_css_spctrl.h`

Purpose: public interface for loading, starting, stopping, querying, and unloading SP firmware.

- Important symbols/configuration:
  - `ia_css_spctrl_cfg` bundles firmware metadata:
    - DDR offset for data segment, DMEM addresses/sizes for data and BSS,
    - DMEM addresses of SP control/state structures,
    - SP entry point, firmware pointer/size, optional `program_name`.
  - Declares lifecycle/query APIs:
    - `get_sp_code_addr()`
    - `ia_css_spctrl_load_fw()`, `ia_css_spctrl_unload_fw()`
    - `ia_css_spctrl_start()`, `ia_css_spctrl_stop()`
    - `ia_css_spctrl_get_state()`, `ia_css_spctrl_is_idle()`
    - `sh_css_spctrl_reload_fw()`

- Dependencies:
  - `system_global.h` for platform/SP types such as `sp_ID_t`.
  - `ia_css_err.h` for error conventions.
  - `ia_css_spctrl_comm.h` for shared state enum and DMEM init structure.

- Integration role:
  - Boundary between generic runtime code and the lower-level SP control implementation in `spctrl.c`.
  - Encodes firmware layout assumptions that callers must provide correctly.

- Risks:
  - Header promises `ia_css_spctrl_stop()` but the provided implementation file does not define it.
  - Several fields are hardware-address-sensitive; bad offsets or DMEM addresses would break SP boot.
  - `program_name` is documented as simulation-only, so consumers should not assume runtime effect on hardware.

- Study notes:
  - Treat `ia_css_spctrl_cfg` as ABI-like input: field meanings are tightly coupled to firmware image layout and SP DMEM protocol.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/spctrl/interface/ia_css_spctrl_comm.h`

Purpose: shared control-plane definitions for SP software state and the DMEM initialization block written before SP start.

- Important symbols/configuration:
  - `ia_css_spctrl_sp_sw_state` enum: `TERMINATED`, `INITIALIZED`, `CONNECTED`, `RUNNING`.
  - `struct ia_css_sp_init_dmem_cfg` describes firmware data/BSS placement and target `sp_id`.
  - `SIZE_OF_IA_CSS_SP_INIT_DMEM_CFG_STRUCT` plus `static_assert(...)` enforce exact layout size.

- Dependencies:
  - `type_support.h` for `ia_css_ptr`, `u32`, `sp_ID_t`.
  - `linux/build_bug.h` for compile-time assertion support.

- Integration role:
  - Serves as the contract between host code and SP firmware for DMEM bootstrapping.
  - The size check guards against host/compiler layout drift that would corrupt SP-visible memory.

- Risks:
  - Layout validation checks total size only, not field offsets/padding placement beyond that total.
  - The structure contains mixed-width types and a platform-dependent pointer type; cross-environment portability depends on `ia_css_ptr` and `sp_ID_t` staying compatible with firmware expectations.

- Study notes:
  - This file is ABI-relevant. The compile-time size expression is one of the strongest clues that the host writes this struct verbatim into device-visible memory.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/spctrl/src/spctrl.c`

Purpose: implementation of SP firmware lifecycle management, including firmware upload to DDR, SP cache programming, DMEM init, and basic state/idle queries.

- Important symbols/configuration:
  - `struct spctrl_context_info` caches per-SP firmware state: copied DMEM init block, control/state DMEM addresses, entry point, allocated code address/size, program name.
  - `spctrl_cofig_info[N_SP_ID]` and `spctrl_loaded[N_SP_ID]` track per-SP runtime state.
  - `ia_css_spctrl_load_fw()`:
    - validates inputs,
    - fills `dmem_config`,
    - allocates DDR buffer with `hmm_alloc()`,
    - copies firmware with `hmm_store()`,
    - computes `ddr_data_addr = code_addr + ddr_data_offset`,
    - checks DMA alignment to `HIVE_ISP_DDR_WORD_BYTES`,
    - programs SP I-cache base and invalidates cache.
  - `ia_css_spctrl_start()` writes the DMEM init struct via `sp_dmem_store()`, programs `SP_START_ADDR_REG`, then sets `SP_RUN_BIT` and `SP_START_BIT`.
  - `ia_css_spctrl_unload_fw()` frees the cached DDR firmware allocation.
  - `ia_css_spctrl_get_state()` only reads state for `SP0_ID`, via `sp_address_of(sp_sw_state)`.
  - `sh_css_spctrl_reload_fw()` replays I-cache programming without reallocation.

- Dependencies:
  - HMM memory manager: `hmm_alloc()`, `hmm_store()`, `hmm_free()`.
  - SP hardware interface from `sp.h`: `sp_ctrl_store`, `sp_ctrl_setbit`, `sp_ctrl_getbit`, `sp_dmem_store`, `sp_dmem_load_uint32`, `sp_address_of`, register/bit macros.
  - AtomISP support headers: `ia_css_types.h`, `ia_css_spctrl.h`, `ia_css_debug.h`, `assert_support.h`.

- Integration role:
  - Main host-side bridge between firmware blobs and the SP execution environment.
  - Converts higher-level `ia_css_spctrl_cfg` input into hardware register writes and device-visible DMEM state.

- Risks:
  - `spctrl_cofig_info` appears misspelled but is used consistently; low functional risk, higher maintainability cost.
  - `ia_css_spctrl_get_state()` ignores `spctrl_state_dmem_addr` and only handles `SP0_ID`; multi-SP state handling looks incomplete in this view.
  - No synchronization around global per-SP state arrays.
  - `code_size` is stored in the context struct but never populated here.
  - `ia_css_spctrl_stop()` is declared in the header but absent from this file.
  - The pointer-width check only ensures `ia_css_ptr <= hrt_data`; other firmware/host ABI mismatches are not validated.

- Study notes:
  - The critical boot path is: host allocates/copies firmware to DDR -> programs SP I-cache base -> writes DMEM init descriptor -> sets SP start/run bits.
  - Pay attention to alignment and verbatim struct writes; those are likely failure points when porting or debugging firmware startup.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/tagger/interface/ia_css_tagger_common.h`

Purpose: shared definition of the tagger circular-buffer element used by the SP/host tagging path.

- Important symbols/configuration:
  - `MAX_CB_ELEMS_FOR_TAGGER 14`, documented as one less than `NUM_CONTINUOUS_FRAMES` elsewhere.
  - `ia_css_tagger_buf_sp_elem_t` contains `frame`, `param`, `mark`, `lock`, and debug-only `exp_id`.

- Dependencies:
  - `system_local.h` and `type_support.h` for platform-local and fixed-width types.

- Integration role:
  - Defines the data unit stored in the tagger’s circular buffer; likely shared across firmware/host boundaries due to the compact fixed-width layout.

- Risks:
  - The size relationship to `NUM_CONTINUOUS_FRAMES` is comment-only in this file; drift is possible if that external constant changes.
  - The struct has no explicit packing/size assertion despite likely cross-boundary use.

- Study notes:
  - `mark` and `lock` suggest per-slot state management; `exp_id` is explicitly non-functional debug metadata.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/timer/src/timer.c`

Purpose: thin wrapper for reading the current hardware/general-purpose timer into an AtomISP clock-tick struct.

- Important symbols/configuration:
  - `ia_css_timer_get_current_tick(struct ia_css_clock_tick *curr_ts)` validates the pointer, then writes `curr_ts->ticks = gp_timer_read(GP_TIMER_SEL)` cast to `clock_value_t`.

- Dependencies:
  - `ia_css_timer.h` for `struct ia_css_clock_tick`.
  - `gp_timer.h` for `gp_timer_read()` and `GP_TIMER_SEL`.
  - `assert_support.h` and `type_support.h`.

- Integration role:
  - Normalizes timer access for the rest of the runtime behind an AtomISP-specific API.

- Risks:
  - Minimal logic; main risk is type-width/truncation if `clock_value_t` is narrower than the hardware timer.
  - The include of `sh_css_legacy.h` is commented as providing `IA_CSS_PIPE_ID_NUM`, but that symbol is not used here.

- Study notes:
  - This is effectively a portability shim around the GP timer backend.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/scalar_processor_2400_params.h`

Purpose: compatibility/header-indirection layer for scalar processor 2400 parameters.

- Important symbols/configuration:
  - Only includes `cell_params.h`; no local declarations beyond the include guard.

- Dependencies:
  - `cell_params.h` holds the actual parameter definitions.

- Integration role:
  - Provides a processor-specific include name while reusing generic cell parameter definitions.

- Risks:
  - No local content, so any scalar-processor-specific assumptions are entirely delegated to `cell_params.h`.
  - Renaming or changing `cell_params.h` semantics would silently affect all users of this wrapper.

- Study notes:
  - This file is a naming/abstraction alias, not an implementation point.

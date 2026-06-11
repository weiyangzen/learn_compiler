## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_kms.h`
- Purpose: central KMS/display header for vmwgfx; defines display-unit abstractions, framebuffer/atomic state wrappers, dirty/update helper closures, and cross-file KMS entry points for legacy, screen-object, and STDU paths.
- Important symbols: `struct vmw_du_update_plane` callback vtable drives plane updates in staged phases (`calc_fifo_size`, `post_prepare`, `pre_clip`, `clip`, `post_clip`); `struct vmw_kms_dirty` is the generic clip-iteration closure for dirty/readback helpers; `struct vmw_display_unit` folds `drm_crtc`, `drm_encoder`, `drm_connector`, primary plane, and cursor plane into one hardware-facing unit.
- State wrappers: `vmw_framebuffer[_surface/_bo]`, `vmw_crtc_state`, `vmw_plane_state`, `vmw_connector_state`; `vmw_plane_state` carries user object backing, BO size, pin count, CPU-blit info, and cursor state.
- Configuration/constants: `vmw_primary_plane_formats[]` limits primary scanout formats to XRGB8888/ARGB8888/RGB565/XRGB1555.
- Dependencies/integration: heavily depends on DRM atomic/KMS types and vmwgfx-private types (`vmw_private`, `vmw_user_object`, `vmw_fence_obj`, `vmw_cursor_plane`); exports prototypes used by `vmwgfx_ldu.c`, `vmwgfx_scrn.c`, and STDU code.
- Risks/study notes: API relies on strict callback contracts and shared coordinate conventions; `vmw_du_translate_to_crtc()` shows source-vs-CRTC translation is fixed-point (`src_x/src_y >> 16`), so off-by-one/space-mismatch bugs are easy here.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_ldu.c`
- Purpose: implements the legacy display-unit backend using SVGA legacy registers rather than screen objects.
- Important symbols: `struct vmw_legacy_display` tracks active LDUs and the currently pinned framebuffer; `vmw_ldu_commit_list()` programs topology/register state; `vmw_ldu_add_active()` / `vmw_ldu_del_active()` manage active outputs and framebuffer pin/unpin lifecycle.
- Display flow: atomic primary-plane update selects the current framebuffer, updates the active list, commits SVGA register state, and optionally emits `SVGA_CMD_UPDATE` dirty rectangles via `vmw_kms_ldu_do_bo_dirty()` when command FIFO support exists.
- Dependencies/integration: uses generic helpers from `vmwgfx_kms.h`, VKMS vblank hooks, overlay pause/resume while pinning scanout BOs, and `vmw_kms_write_svga()` / `vmw_write()` register programming.
- Configuration: only one display unless `SVGA_CAP_MULTIMON`; topology behavior changes if `SVGA_CAP_DISPLAY_TOPOLOGY` is absent; cursor plane exists only when `vmw_cmd_supported(dev_priv)`.
- Risks/study notes: destruction paths are shared between CRTC/encoder/connector and all funnel into `vmw_ldu_destroy()`, so lifetime assumptions are delicate; framebuffer pinning assumes legacy mode (`active_display_unit == vmw_du_legacy`) and warns otherwise.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_mksstat.h`
- Purpose: compile-time gated support macros/helpers for kernel-internal mksGuestStat timing counters.
- Important symbols: `mksstat_kern_stats_t` currently defines `MKSSTAT_KERN_EXECBUF` and `MKSSTAT_KERN_COTABLE_RESIZE`; page-layout helpers compute where stats/info/strings live relative to the descriptor page set.
- Core mechanism: `MKS_STAT_TIME_DECL/PUSH/POP` wraps timed regions, finds a per-pid kernel slot, tracks nesting via `mksstat_kern_top_timer`, and updates `MKSGuestStatCounterTime` counters with `rdtsc()` deltas.
- Dependencies/integration: only active under `CONFIG_DRM_VMWGFX_MKSSTATS`; expects `dev_priv` fields such as `mksstat_kern_pids/pages/top_timer` and a function `vmw_mksstat_get_kern_slot()`.
- Risks/study notes: macros assume `dev_priv` and `current` are in scope; timing is x86-style `rdtsc()` based and nesting compensation subtracts child time from parent `selfCycles`, so misuse around reentrancy or slot churn can skew accounting.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_mob.c`
- Purpose: guest-backed Memory Object (MOB) page-table construction/binding plus setup/teardown of SVGA object tables backed by MOBs.
- Important symbols: `struct vmw_mob` stores page-table BO, page count, page-table depth, root DMA page, and bound MOB id; `pre_dx_tables[]` / `dx_tables[]` define compile-time object-table layouts.
- Key logic: `vmw_mob_calculate_pt_pages()` sizes multi-level page tables; `vmw_mob_pt_setup()` builds level-0..2 page tables over scatter-gather DMA pages; `vmw_mob_bind()` emits `SVGA_3D_CMD_DEFINE_GB_MOB64`; `vmw_mob_unbind()` emits `DESTROY_GB_MOB`.
- Object-table integration: `vmw_otables_setup()` clones the right table template depending on `has_sm4_context(dev_priv)`, allocates one BO for all enabled tables, then issues `SET_OTABLE_BASE64` commands per table.
- Dependencies: uses TTM reservation/pinning, vmwgfx BO helpers, FIFO command reservation/commit, scatter-gather iteration (`vmw_piter`), and SVGA3D MOB/OTable command structures.
- Risks/study notes: several `BUG_ON`s encode hard assumptions around page-table depth and reservation success; failure unwinding is careful but partial setup means teardown correctness is important; 32-bit vs 64-bit builds change PPN entry width and MOB format constants.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_msg.c`
- Purpose: host backdoor/RPCI messaging layer plus mksGuestStat ioctl plumbing.
- Important symbols: `struct rpc_channel` carries channel id and cookies; `vmw_open_channel()`, `vmw_send_msg()`, `vmw_recv_msg()`, `vmw_close_channel()` implement the RPCI protocol over VMware hypercalls; `vmw_msg_enabled` globally gates backdoor use.
- Messaging behavior: supports normal and high-bandwidth ports, retries around checkpoint (`MESSAGE_STATUS_CPT`), and falls back to 4-byte payload chunks when HB is unavailable or encrypted memory blocks direct access.
- Public integration: `vmw_host_get_guestinfo()`, `vmw_host_printf()`, and `vmw_msg_ioctl()` expose host interaction; the ioctl copies a user string in, optionally copies a reply out, and caps message size at `PAGE_SIZE`.
- mksstat integration: hypervisor PPN add/remove/reset helpers back `vmw_mksstat_*_ioctl`; when `CONFIG_DRM_VMWGFX_MKSSTATS` is enabled, the file also allocates kernel-owned descriptor pages, hashes pids into slots, and registers per-pid kernel counters.
- Dependencies: architecture-specific hypercall wrappers from `vmwgfx_msg_x86.h`/`_arm64.h`, `vmwgfx_mksstat.h`, Linux user-copy/pinning APIs, and `dev_priv` mksstat arrays.
- Risks/study notes: many paths collapse failures to `-EINVAL`, so debugging root cause may require tracing; user-page pinning for mksstat uses `FOLL_LONGTERM`, and cleanup relies on slot atomics matching process group ids.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_msg_arm64.h`
- Purpose: arm64 implementation of VMware backdoor hypercalls by encoding x86-style I/O semantics into ARM register conventions.
- Important symbols/configuration: port constants `0x5658/0x5659`, magic `0x564D5868`, and synthetic `x7` bitfields (`X86_IO_*`) emulate x86 I/O width/direction/string flags.
- Exposed API: `vmware_hypercall1/5/6/7()` for standard backdoor calls and `vmware_hypercall_hb_{out,in}()` for high-bandwidth transfers.
- Dependencies/integration: only compiled on `__aarch64__`; used by `vmwgfx_msg.c` as a drop-in replacement for x86 `asm/vmware.h` helpers.
- Risks/study notes: interface is extremely ABI-sensitive; outputs are returned through specific registers and `asm_inline volatile("mrs xzr, mdccsr_el0;")` is the actual hypercall trigger, so any calling-convention mismatch breaks host communication.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_msg_x86.h`
- Purpose: minimal x86/x86_64 shim that imports VMware backdoor helpers from `asm/vmware.h`.
- Important symbols: no local logic; inclusion itself selects the x86 hypercall implementation.
- Dependencies/integration: paired with `vmwgfx_msg_arm64.h`; `vmwgfx_msg.c` includes both and relies on the architecture preprocessor guards.
- Risks/study notes: almost all behavior is outside this file, so real study target on x86 is the kernel’s `asm/vmware.h` API contract.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_overlay.c`
- Purpose: manages video overlay streams/Xv-style ports using FIFO escape commands.
- Important symbols: `struct vmw_overlay` owns a mutex and a fixed array of one `vmw_stream`; `vmw_overlay_send_put()` emits `SVGA_ESCAPE_VMWARE_VIDEO_SET_REGS` plus flush; `vmw_overlay_send_stop()` disables a stream.
- Buffer handling: `vmw_overlay_move_buffer()` chooses VRAM-only vs VRAM-or-GMR pinning depending on active display-unit mode; pause/stop paths remove the no-evict pin and optionally keep the buffer around for later resume.
- Public integration: `vmw_overlay_ioctl()` validates stream ownership and BO handle, then updates or stops the stream; KMS code calls `vmw_overlay_pause_all()` / `resume_all()` around scanout BO changes.
- Dependencies: escape-command structs from `svga_overlay.h`/`svga_escape.h`, vmwgfx BO pin/unpin helpers, resource lookup, and active display-unit mode.
- Risks/study notes: only one stream is supported (`VMW_MAX_NUM_STREAMS 1`); stream state is shared mutable state under a single mutex, and stop/resume correctness depends on buffer reference ownership and `saved` register snapshots.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_page_dirty.c`
- Purpose: tracks CPU dirtied pages in guest-backed BOs and mediates synchronization between shared mappings and device resources.
- Important symbols: `struct vmw_bo_dirty` stores refcount, dirty range bounds, current tracking method, hysteresis counter, and a per-page bitmap; methods are `VMW_BO_DIRTY_PAGETABLE` and `VMW_BO_DIRTY_MKWRITE`.
- Core logic: pagetable scanning uses `clean_record_shared_mapping_range()` to harvest hardware dirty bits; mkwrite mode write-protects pages and records dirties in `vmw_bo_vm_mkwrite()`. Heuristics switch methods after repeated “too clean” or “too dirty” scans.
- Integration: `vmw_bo_dirty_transfer_to_res()` and `vmw_bo_dirty_clear[_res]()` move or clear dirty ranges for attached `vmw_resource`s; `vmw_bo_vm_fault()` blocks prefaulting across dirty resources by calling `vmw_resources_clean()`.
- Dependencies: DRM VMA nodes, TTM BO VM fault helpers, shared-mapping dirty/write-protect helpers, resource layer callbacks, and VM fault semantics.
- Risks/study notes: range math is page-based and subtle; `vmw_bo_dirty_transfer_to_res()` uses `res_end = max(res_end, dirty->end)`, so study that loop carefully when auditing correctness; fault path explicitly strips `FAULT_FLAG_ALLOW_RETRY` because `mkwrite()` handling is fragile.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_prime.c`
- Purpose: dma-buf/PRIME interop glue for vmwgfx handles and BOs.
- Important symbols: `vmw_prime_dmabuf_ops` leaves attach/map/unmap mostly unimplemented (`-ENOSYS`), indicating vmwgfx does not provide general exporter/importer scatterlist support here.
- Handle conversion: `vmw_prime_fd_to_handle()` tries TTM PRIME first, then GEM PRIME fallback; `vmw_prime_handle_to_fd()` chooses between TTM PRIME and GEM PRIME based on handle range, BO type, and whether a surface handle aliases the BO.
- Dependencies/integration: relies on TTM object files, vmwgfx user-BO lookup, surface-handle lookup helpers, and generic DRM PRIME helpers.
- Risks/study notes: PRIME support is partial by design; handle-vs-surface resolution logic is vmwgfx-specific and important for userspace compatibility with surface-backed buffers.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_reg.h`
- Purpose: tiny kernel-space SVGA register helper header.
- Important symbols: `struct svga_guest_mem_descriptor`, `struct svga_fifo_cmd_fence`, and sync flags `SVGA_SYNC_GENERIC` / `SVGA_SYNC_FIFOFULL`.
- Dependencies/integration: pulls in `device_include/svga3d_reg.h`, so it serves mainly as a thin vmwgfx-local augmentation layer over SVGA device definitions.
- Risks/study notes: ABI-facing layout matters because these structs mirror virtual hardware command/register formats.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_resource.c`
- Purpose: core lifecycle, validation, eviction, dirtying, pinning, and lookup logic for vmwgfx resources.
- Important symbols: `vmw_resource_mob_attach/detach()` maintain an RB tree of resources attached to a guest-memory BO; `vmw_resource_validate()` drives create/bind/dirty-sync with LRU eviction fallback; `vmw_resource_unreserve()` requeues evictable resources onto per-type LRUs.
- Resource lifecycle: `vmw_resource_init()` sets baseline state; `vmw_resource_release()` handles unbind, dirty cleanup, binding-list destruction, guest-memory BO unref, hardware destroy, and id removal; `vmw_resource_alloc_id()` / `release_id()` wrap per-type `idr`s.
- Guest-memory integration: `vmw_resource_check_buffer()` allocates/reserves/validates backup BOs; `vmw_resource_do_evict()` unbinds/destroys hardware state and marks guest memory dirty; `vmw_resource_unbind_list()` bulk-unbinds all resources attached to a moving MOB.
- Query support: `vmw_query_readback_all()` and `vmw_query_move_notify()` ensure DX query state is read back before a query MOB leaves MOB memory.
- Risks/study notes: concurrency is layered across `resource_lock`, `cmdbuf_mutex`, `binding_mutex`, BO reservations, and ww tickets; several fields are booleans with non-boolean-looking assignments (`guest_memory_size = false/true`) worth auditing; `vmw_resource_evict_type()` declares a `ww_acquire_ctx ticket` without visible initialization before passing it downward.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_resource_priv.h`
- Purpose: private declarations for the generic resource framework.
- Important symbols: `struct vmw_user_resource_conv` maps TTM base objects to typed `vmw_resource`s; `struct vmw_res_func` is the per-resource-type vtable covering create/destroy/bind/unbind/dirty/clean operations; `struct vmw_simple_resource_func` extends that for “simple resource” ioctl helpers.
- Configuration/constants: `VMW_IDA_ACC_SIZE` documents estimated extra memory for ida/idr-style storage; `enum vmw_cmdbuf_res_state` classifies staged resource operations.
- Dependencies/integration: foundational header for `vmwgfx_resource.c`, `vmwgfx_shader.c`, `vmwgfx_so.c`, and `vmwgfx_simple_resource.c`.
- Risks/study notes: comments document the expected contract for each callback; reading this file first helps interpret almost every other vmwgfx resource implementation.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_scrn.c`
- Purpose: implements Screen Object display units (SOU), including KMS object setup, scanout BO management, dirty blits, and readback.
- Important symbols: `struct vmw_screen_object_unit` adds backing BO state and a `defined` flag to `vmw_display_unit`; `vmw_sou_fifo_create()` / `vmw_sou_fifo_destroy()` manage `SVGA_CMD_DEFINE_SCREEN` / `DESTROY_SCREEN`.
- Plane/update flow: primary-plane `prepare_fb` allocates or reuses a pinned VRAM BO sized to CRTC dimensions; atomic update blits either from BO-backed framebuffers (`BLIT_GMRFB_TO_SCREEN`) or surface-backed framebuffers (`SVGA_3D_CMD_BLIT_SURFACE_TO_SCREEN`) through `vmw_du_helper_plane_update()`.
- Dirty/readback helpers: `vmw_kms_sou_do_surface_dirty()`, `vmw_kms_sou_do_bo_dirty()`, and `vmw_kms_sou_readback()` build clip commands via `vmw_kms_dirty` callbacks after validating source surface/BO state.
- Dependencies/integration: uses KMS abstractions from `vmwgfx_kms.h`, VKMS atomic/vblank hooks, validation context helpers, overlay pause/resume around backing-store allocation, and SVGA screen-object/FIFO commands.
- Risks/study notes: SOU assumes 32bpp scanout backing (`*4` size/pitch math); GUI placement comes from connector state; screen destruction does a forced sync via `vmw_fallback_wait()`, so error handling here affects modeset robustness.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_shader.c`
- Purpose: shader resource management for both guest-backed shaders and DX/command-buffer-managed shaders, plus user ioctls.
- Important symbols: `struct vmw_shader` stores shader type/size/signature counts; `struct vmw_dx_shader` ties a shader to a context and cotable; `vmw_gb_shader_func` and `vmw_dx_shader_func` define two resource behaviors.
- Guest-backed path: `vmw_gb_shader_create()` allocates an id and emits `DEFINE_GB_SHADER`; `bind/unbind` attach or detach the backing MOB; `destroy` emits `DESTROY_GB_SHADER` and decrements FIFO resource accounting.
- DX path: creation mostly means “unscrub” previously committed shader state; `vmw_dx_shader_commit_notify()` tracks whether a shader became committed/removed through user command submission and mirrors cotable membership.
- Userspace integration: `vmw_shader_define_ioctl()` and `vmw_shader_destroy_ioctl()` expose shader creation/destruction; compat helpers (`vmw_compat_shader_add`, `vmw_shader_lookup/remove`) stage shaders in command-buffer resource managers keyed by shader id and type.
- Risks/study notes: shader-key packing reserves 20 bits for user id and 4 for type; DX shader destroy is intentionally `NULL` because cotable/context teardown is expected to handle it, so lifetime reasoning spans multiple modules.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_simple_resource.c`
- Purpose: generic helper for user-visible “simple resources” that fit the standard `vmw_res_func` model plus a type-specific init routine.
- Important symbols: `struct vmw_user_simple_resource` embeds a TTM base object plus `vmw_simple_resource`; `vmw_simple_resource_create_ioctl()` allocates, initializes, registers a TTM object, and writes back the user handle.
- Lifecycle: `vmw_simple_resource_init()` calls generic `vmw_resource_init()` then the type-specific `init`; `vmw_simple_resource_base_release()` drops the resource ref when the last base-object ref disappears.
- Dependencies/integration: driven by `struct vmw_simple_resource_func` from `vmwgfx_resource_priv.h`; intended for other modules to reuse rather than define repetitive create/lookup ioctls.
- Risks/study notes: allocation size is `offsetof(..., simple) + func->size`, so `func->size` must exactly match the derived resource payload layout.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_so.c`
- Purpose: manages DX “views” and related screen-object/cotable bookkeeping for resources referenced from command streams.
- Important symbols: `struct vmw_view` stores immutable context/surface/cotable references, command bytes for re-creation, per-view ids/types, and binding lists; `vmw_view_func` is a non-guest-memory resource with custom create/commit behavior.
- Core behavior: committed views are added to both the pointed-to surface’s `view_list` and the owning cotable list; `vmw_view_create()` replays a saved define command, patching the current surface id; `vmw_view_destroy()` emits the matching destroy command and unlinks bookkeeping.
- Command-buffer integration: `vmw_view_add()` stages a view resource keyed by `(user_key, view_type)`; `vmw_view_remove()` stages removal; `vmw_view_commit_notify()` transitions staged resources to committed state when command submission succeeds.
- Dependencies: relies on `binding_mutex`, cotable helpers, command-buffer resource manager APIs, surface resource types, and device command ids in `vmw_view_destroy_cmds[]` / `vmw_view_cotables[]`.
- Risks/study notes: this code preserves copied define commands verbatim and mutates only ids, so ABI/layout assumptions are guarded by `BUILD_BUG_ON`s in `vmw_so_build_asserts()`; view correctness is tightly coupled to surface eviction and cotable scrubbing order.

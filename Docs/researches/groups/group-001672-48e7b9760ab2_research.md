## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_domain.c`
- Purpose: implements GEM cache/domain transitions for CPU, WC, GTT, render, and display access, plus userspace cache/set-domain ioctls.
- Important symbols: `flush_write_domain()` is the core state machine; `i915_gem_object_set_to_{wc,gtt,cpu}_domain()` wait for GPU, pin pages, flush prior writers, then update `read_domains`, `write_domain`, `obj->mm.dirty`; `i915_gem_object_set_cache_level()` changes PAT/cache policy by marking cache dirty and unbinding all VMA; `i915_gem_object_prepare_{read,write}()` compute `CLFLUSH_BEFORE/AFTER`; `i915_gem_object_pin_to_display_plane()` forces display-safe cache policy and GGTT pinning.
- Dependencies/configuration: heavily depends on object state in `drm_i915_gem_object` (`cache_dirty`, `cache_coherent`, `pat_set_by_user`, `read_domains`, `write_domain`), page pinning, VMA iteration, frontbuffer flush/invalidate, and platform gates like `IS_DGFX`, `HAS_LLC`, `HAS_WT`, `HAS_LMEM`, `GRAPHICS_VER_FULL`.
- Integration role: this is the coherency boundary between CPU mappings/ioctls, execbuf/GPU rendering, GGTT display scanout, and backing-page acquisition; other paths rely on these helpers before direct CPU/GTT access or display pinning.
- Risks/study notes: correctness depends on subtle cache policy exceptions for user-set PAT objects and scanout buffers; mismanaging `cache_dirty` or `read/write_domain` can yield stale reads or display corruption. Study the “pat set by user” fast paths, the display-specific forced flush path, and why `prepare_read/write()` intentionally sometimes avoids immediate clflush.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_domain.h`
- Purpose: narrow public header for domain-layer cache-level mutation.
- Important symbols: exports only `i915_gem_object_set_cache_level()`.
- Dependencies/configuration: forward-declares `drm_i915_gem_object` and `enum i915_cache_level`, keeping callers decoupled from implementation details.
- Integration role: lets other GEM/display code request cache-policy transitions without pulling in the full domain implementation.
- Risks/study notes: minimal surface area suggests cache-level changes are intended to stay centralized in `i915_gem_domain.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_execbuffer.c`
- Purpose: full execbuf ioctl pipeline: validate user input, resolve handles to VMA, reserve address space, perform relocations, run command parser/security handling, create requests, wire fences, and queue GPU execution.
- Important symbols: `struct i915_execbuffer` is the per-ioctl state carrier; `eb_create()/eb_lookup_vmas()/eb_validate_vmas()/eb_reserve()` implement object/VMA preparation; relocation machinery centers on `reloc_cache`, `eb_relocate_vma()`, and slowpath `eb_relocate_parse_slow()`; request submission uses `eb_requests_create()`, `eb_move_to_gpu()`, `eb_submit()`, `eb_requests_add()`; top-level entry is `i915_gem_execbuffer2_ioctl()` via `i915_gem_do_execbuffer()`.
- Dependencies/configuration: depends on GEM object/VMA locking and pinning, `ww` locking, userptr handling under `CONFIG_MMU_NOTIFIER`, cmd parser policy, GT PM wakerefs, syncobj/timeline fence APIs, context/engine selection, and many ABI flags (`I915_EXEC_*`, `EXEC_OBJECT_*`, internal `__EXEC_*` bits).
- Integration role: this is the main userspace GPU submission ABI. It ties together object lookup tables, VM binding policy, relocation patching, cache/domain prep (`i915_gem_object_prepare_write()`, `set_to_gtt_domain()`), request timelines, protected content checks, and fence import/export.
- Risks/study notes: largest risk surface is state rollback across slowpaths and `-EDEADLK` backoff. Relocation code mutates object contents before all later failures are known, so error handling preserves ABI hints carefully. Study the pass-based reservation strategy, direct-LUT vs hashed handle lookup, parallel context batching, and the distinction between “request created”, “request committed”, and “request queued”.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_internal.c`
- Purpose: implements “internal” private GEM objects backed by freshly allocated volatile pages rather than userspace-visible backing storage.
- Important symbols: `i915_gem_object_get_pages_internal()` allocates an `sg_table` with variable page orders and retries at smaller orders if DMA mapping fails; `i915_gem_object_put_pages_internal()` tears pages down and resets dirty/domain state; `__i915_gem_object_create_internal()` initializes the object as volatile, CPU-domain-owned, and cache coherent according to LLC presence.
- Dependencies/configuration: depends on scatterlist helpers, GTT page preparation/finish, object alloc/init helpers, and platform quirks like `IS_I965GM/I965G` forcing `DMA32`.
- Integration role: provides a backend for private driver BOs such as ring buffers or similar short-lived pinned internal allocations where persistence across reclaim is not required.
- Risks/study notes: contents are explicitly volatile and not zeroed here; callers must assume data is valid only while pinned. The fallback from large-order allocations to order-0 pages is important for reliability and fragmentation behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_internal.h`
- Purpose: declarations for creating internal/volatile GEM objects.
- Important symbols: `i915_gem_object_create_internal()` and the lower-level `__i915_gem_object_create_internal()` with custom ops.
- Dependencies/configuration: only forward declarations and `phys_addr_t`-sized creation interface.
- Integration role: exposes the internal-object backend to other GEM/GT code without exporting implementation details.
- Risks/study notes: the split API signals a common pattern: default internal ops vs specialized internal object types that reuse the same allocation/init flow.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_ioctls.h`
- Purpose: central prototypes for GEM userspace ioctls.
- Important symbols: declarations for creation, execbuffer, mmap, caching, tiling, pread/pwrite, wait, busy, userptr, throttle, etc.
- Dependencies/configuration: depends only on `drm_device`/`drm_file` forward declarations; no policy is encoded here.
- Integration role: shared ABI-facing declaration point used by GEM implementation files and ioctl registration code elsewhere.
- Risks/study notes: useful as an index of the GEM ioctl surface, but it contains no behavior or validation rules itself.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_lmem.c`
- Purpose: local-memory helpers for LMEM-backed GEM objects, including I/O mapping, creation, and data upload helpers.
- Important symbols: `i915_gem_object_lmem_io_map()` maps contiguous LMEM pages through the region iomap; `i915_gem_object_is_lmem()` checks current/effective residency; `__i915_gem_object_create_lmem_with_ps()` and `i915_gem_object_create_lmem()` allocate from `INTEL_REGION_LMEM_0`; `i915_gem_object_create_lmem_from_data()` uploads initial bytes via pinned WC map and flush.
- Dependencies/configuration: depends on memory-region abstraction, region-based object creation, and `HAS_LMEM` callers elsewhere; assumes contiguous objects for direct iomap helper.
- Integration role: this is the GEM-side LMEM convenience layer used by display/GT paths that need explicit local-memory objects or residency checks.
- Risks/study notes: `i915_gem_object_is_lmem()` is only strongly meaningful under lock for migratable+evictable objects; page-size forcing can create objects unsuitable for GTT insertion if misused.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_lmem.h`
- Purpose: public LMEM helper declarations.
- Important symbols: exports `i915_gem_object_lmem_io_map()`, `i915_gem_object_is_lmem()`, LMEM creation helpers, and the page-size-forcing variant.
- Dependencies/configuration: forward declarations only.
- Integration role: gives GEM/display/GT callers a small LMEM-specific interface.
- Risks/study notes: header itself is thin; the semantic caveats live in the `.c` comments, especially around forced page size.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_mman.c`
- Purpose: implements GEM mmap ABI and page-fault handling for CPU/WC/GTT mappings, plus fake mmap-offset allocation and revocation.
- Important symbols: `i915_gem_mmap_ioctl()` is the legacy direct-mmap ioctl; `i915_gem_mmap_offset_ioctl()` allocates fake offsets for modern mmap; `vm_fault_cpu()` remaps page-backed or iomem-backed storage directly; `vm_fault_gtt()` pins/binds GGTT VMA, may use partial views, fences, and userfault tracking; `mmap_offset_attach()` manages per-object `i915_mmap_offset`; `i915_gem_mmap()` resolves VMA nodes to objects/MMO entries.
- Dependencies/configuration: depends on anon inode plumbing, DRM VMA offset manager, runtime PM wakerefs, GGTT/vma APIs, PAT availability, reset locking, user extensions, and optional selftests.
- Integration role: this is the CPU-visible memory bridge for GEM objects. It connects ioctl-prepared offsets to fault handlers, enforces cacheability/mapping type policy, revokes stale mappings on GGTT changes, and supports framebuffer mmap and debug access via `vm_access`.
- Risks/study notes: GTT mmap has many caveats documented in the version comment: snoopable objects, fence pressure, revoke-on-suspend, partial mappings. `vm_fault_gtt()` mixes object locking, RPM, reset exclusion, GGTT eviction, and userfault bookkeeping, so lifetime/revocation rules are a key study topic.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_mman.h`
- Purpose: declarations for GEM mmap entry points and mapping-release helpers.
- Important symbols: `i915_gem_mmap_gtt_version()`, `i915_gem_mmap()`, `i915_gem_dumb_mmap_offset()`, release helpers for GTT and general mmap offsets, and `i915_gem_fb_mmap()`.
- Dependencies/configuration: forward declares VMA-related types only.
- Integration role: small public interface for DRM mmap hookup and for code that must revoke/unmap GEM mappings.
- Risks/study notes: the paired release APIs hint that GGTT-backed mappings need stricter revocation semantics than generic mmap offsets.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object.c`
- Purpose: core GEM object implementation: allocation/init/free lifecycle, cache/PAT coherency bookkeeping, mmap cleanup, page teardown, migration capability checks, object read helpers, and free-work deferral.
- Important symbols: `i915_gem_get_pat_index()` and `i915_gem_object_has_cache_level()` implement cache-level/PAT translation; `i915_gem_object_set_cache_coherency()` and `_set_pat_index()` derive `cache_coherent`/`cache_dirty`; `i915_gem_close_object()` tears down context LUT and mmap permissions on handle close; `__i915_gem_object_pages_fini()` and `__i915_gem_free_object()` form the destruction path; `i915_gem_object_read_from_page()` abstracts page vs iomem reads; migration helpers are `i915_gem_object_{evictable,migratable,can_migrate,migrate}`.
- Dependencies/configuration: depends on DRM GEM object funcs, DMA-buf import/export, TTM region state, frontbuffer/mmap release helpers, RCU-delayed free queues, and platform checks like `IS_DGFX`, `HAS_FLAT_CCS`, `IS_JASPERLAKE`, `IS_ELKHARTLAKE`.
- Integration role: this file is the central implementation of generic GEM object behavior shared across shmem, LMEM, internal, dma-buf, and exec/mmap/display paths.
- Risks/study notes: object destruction is intentionally multi-phase and RCU/deferred because VMA unbind and mmap revoke can sleep. Cache coherency comments are dense but important; they explain why `cache_dirty` is security-relevant for userspace-visible pages and why PAT-user-controlled objects bypass normal cache-level assumptions.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object.h`
- Purpose: primary public GEM object API for i915, exposing object lifecycle, locking, mapping, page access, coherency/domain transitions, migration, and many inline state predicates.
- Important symbols: `struct drm_i915_gem_object` accessors and locking helpers (`i915_gem_object_lookup`, `lock`, `unlock`, `pin_pages`, `pin_map`, `prepare_read/write`, `set_to_{wc,gtt,cpu}_domain`); `__start_cpu_write()` is the inline domain update primitive; many state predicates encode policy (`is_proxy`, `is_framebuffer`, `is_readonly`, `has_struct_page`, `has_iomem`, `is_userptr`).
- Dependencies/configuration: includes GEM/DRM, region, GTT, ww-locking, and VMA types. `CONFIG_MMU_NOTIFIER` gates userptr support. Many helpers require the reservation lock or page pinning.
- Integration role: this is the contract layer used throughout GEM, execbuf, mmap, display, and memory-region code to manipulate BOs safely and consistently.
- Risks/study notes: many helpers are intentionally lock-sensitive; misuse outside required lock/pin contexts can race migration or page backing changes. The header also exposes subtle coherence/domain invariants, so it is a key map for understanding the rest of the subsystem.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object_frontbuffer.c`
- Purpose: frontbuffer tracking/refcount glue between GEM objects and the display frontbuffer invalidation/flush infrastructure.
- Important symbols: `i915_gem_object_frontbuffer_get()` lazily allocates or reuses a per-object `i915_frontbuffer`; `frontbuffer_active()`/`frontbuffer_retire()` hook `i915_active` lifetime to flush-on-retire; `frontbuffer_release()` clears scanout/frontbuffer state and frees via RCU; exported display interface is `i915_display_frontbuffer_interface`.
- Dependencies/configuration: depends on `intel_frontbuffer` display API, `i915_active`, `frontbuffer_lock`, `i915_ggtt_clear_scanout()`, and object display flush helpers.
- Integration role: allows display code to attach frontbuffer state to GEM BOs, receive invalidate/flush callbacks, and keep display scanout synchronization tied to object/request activity.
- Risks/study notes: lifetime is shared across RCU, kref, and `i915_active`; the lazy-install race is handled under `frontbuffer_lock`. Study how retire-time flush differs from explicit `flush_for_display`.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object_frontbuffer.h`
- Purpose: declares the GEM frontbuffer wrapper type and lightweight lookup/flush helpers.
- Important symbols: `struct i915_frontbuffer` wraps `intel_frontbuffer`, `i915_active`, `kref`, and backpointer to object; inline `i915_gem_object_frontbuffer_{flush,invalidate}` fast-path on `rcu_access_pointer`; `i915_gem_object_frontbuffer_lookup()` does RCU+kref-safe lookup.
- Dependencies/configuration: depends on display frontbuffer types and GEM object types.
- Integration role: provides the low-overhead interface used by domain/display/object code to test, look up, and notify object frontbuffers without pulling full implementation details.
- Risks/study notes: lookup logic retries if the pointer changes after `kref_get_unless_zero()`, so consumers get a stable referenced object.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object_types.h`
- Purpose: defines the core GEM object data model: backend ops, cache/mmap enums, mmap-offset structure, page-iterator cache, and the full `drm_i915_gem_object` layout.
- Important symbols: `struct drm_i915_gem_object_ops` backend vtable (`get_pages`, `put_pages`, `migrate`, `mmap_offset`, `mmap_ops`, etc.); `enum i915_cache_level`, `enum i915_map_type`, `enum i915_mmap_type`; `struct drm_i915_gem_object` fields for VMA tracking, LUT handles, mmap offsets, flags, PAT/cache state, domains, placement/region metadata, backing pages/mapping, userptr union data.
- Dependencies/configuration: pulls in DRM GEM, TTM BO, mmu notifier, active tracking, VMA resource, GT defines, and UAPI flags. `CONFIG_MMU_NOTIFIER` materially changes the object union contents and userptr support.
- Integration role: this is the ABI-adjacent internal schema every GEM path relies on. Execbuf, mmap, migration, cache management, display frontbuffering, and freeing all interpret fields defined here.
- Risks/study notes: comments are essential; many fields have strict lock or pinning requirements and some semantics depend on platform generation or whether PAT was user-set. This header is the best place to study object invariants before reading the implementation files.

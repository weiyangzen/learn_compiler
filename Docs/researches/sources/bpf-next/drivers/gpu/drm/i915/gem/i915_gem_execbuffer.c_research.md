# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_execbuffer.c

Source group: `group-001672-48e7b9760ab2`
Grouped report: `Docs/researches/groups/group-001672-48e7b9760ab2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_execbuffer.c`
- Purpose: full execbuf ioctl pipeline: validate user input, resolve handles to VMA, reserve address space, perform relocations, run command parser/security handling, create requests, wire fences, and queue GPU execution.
- Important symbols: `struct i915_execbuffer` is the per-ioctl state carrier; `eb_create()/eb_lookup_vmas()/eb_validate_vmas()/eb_reserve()` implement object/VMA preparation; relocation machinery centers on `reloc_cache`, `eb_relocate_vma()`, and slowpath `eb_relocate_parse_slow()`; request submission uses `eb_requests_create()`, `eb_move_to_gpu()`, `eb_submit()`, `eb_requests_add()`; top-level entry is `i915_gem_execbuffer2_ioctl()` via `i915_gem_do_execbuffer()`.
- Dependencies/configuration: depends on GEM object/VMA locking and pinning, `ww` locking, userptr handling under `CONFIG_MMU_NOTIFIER`, cmd parser policy, GT PM wakerefs, syncobj/timeline fence APIs, context/engine selection, and many ABI flags (`I915_EXEC_*`, `EXEC_OBJECT_*`, internal `__EXEC_*` bits).
- Integration role: this is the main userspace GPU submission ABI. It ties together object lookup tables, VM binding policy, relocation patching, cache/domain prep (`i915_gem_object_prepare_write()`, `set_to_gtt_domain()`), request timelines, protected content checks, and fence import/export.
- Risks/study notes: largest risk surface is state rollback across slowpaths and `-EDEADLK` backoff. Relocation code mutates object contents before all later failures are known, so error handling preserves ABI hints carefully. Study the pass-based reservation strategy, direct-LUT vs hashed handle lookup, parallel context batching, and the distinction between “request created”, “request committed”, and “request queued”.

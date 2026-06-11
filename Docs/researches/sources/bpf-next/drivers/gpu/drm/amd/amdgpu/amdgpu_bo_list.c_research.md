# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_bo_list.c

Source group: `group-001320-82d3b3aba3a6`
Grouped report: `Docs/researches/groups/group-001320-82d3b3aba3a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_bo_list.c`
- Purpose: userspace BO-list object management for command submission. It converts userspace handle arrays into internal ordered `amdgpu_bo_list` objects stored per file descriptor.
- Important symbols/config: limits are `AMDGPU_BO_LIST_MAX_PRIORITY` 32, `AMDGPU_BO_LIST_NUM_BUCKETS` 33, and `AMDGPU_BO_LIST_MAX_ENTRIES` 128K. Lists are refcounted with `kref` and freed via RCU (`amdgpu_bo_list_free_rcu`).
- Core flows: `amdgpu_bo_create_list_entry_array` copies user-provided `drm_amdgpu_bo_list_entry` arrays, tolerating older/smaller entry sizes. `amdgpu_bo_list_create` resolves GEM handles to BO refs, partitions userptr BOs to the tail of the array, sorts non-userptr entries by priority, records special GDS/GWS/OA objects, and initializes the list mutex. IOCTL operations create/destroy/update `idr`-managed handles in `amdgpu_fpriv`.
- Dependencies/integration: depends on GEM lookup, BO refcounting, TTM userptr detection (`amdgpu_ttm_tt_get_usermm`), per-file `idr` storage, tracepoints, and later command-submission code that will consume the sorted entries.
- Risks: userptr BOs are only accepted if they belong to `current->mm`; otherwise creation fails with `-EPERM`. Update replaces the entire list handle atomically but relies on callers to manage handle lifetimes correctly. Sorting only applies to the non-userptr prefix; any consumer must respect `first_userptr`.
- Study notes: the file does not submit or reserve BOs itself; it is a preprocessing/cache layer for CS. The `AMDGPU_BO_LIST_NUM_BUCKETS` macro is unused in this visible file.

# Research: sources/bpf-next/drivers/base/firmware_loader/firmware.h

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/firmware_loader/firmware.h`
- Purpose: internal header defining firmware loader options, shared state, and helper interfaces.
- Important symbols: `enum fw_opt`, `enum fw_status`, `struct fw_state`, `struct fw_priv`, state helpers (`fw_state_*`), request/cache helpers (`alloc_lookup_fw_priv()`, `assign_fw()`, `free_fw_priv()`), and paged-buffer helpers.
- Dependencies: generic firmware API types, kref/list/completion primitives, optional paged-buffer and user-helper fields under config guards.
- Integration role: this is the core ABI between `main.c`, `fallback*.c`, and `sysfs*.c`.
- Risks / study notes: `__fw_state_set()` also removes `pending_list` entries when transitioning to DONE/ABORTED, so state transitions have list-management side effects; `FW_OPT_PARTIAL` semantics require preallocated buffers and affect batching/decompression behavior.

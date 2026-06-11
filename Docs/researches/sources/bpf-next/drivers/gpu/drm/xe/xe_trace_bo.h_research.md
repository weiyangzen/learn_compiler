# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_trace_bo.h

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_trace_bo.h`
- Purpose: BO-, VMA-, and VM-focused tracepoint header for memory-management events.
- Important symbols: `xe_bo` event class for size/flags/VM association, `xe_bo_move` for placement migration with human-readable `xe_mem_type_to_name[]`, `xe_vma` event class for ASID/address/userptr ranges, and `xe_vm` event class for VM lifecycle/rebind-worker events.
- Dependencies/integration: depends on `xe_bo`, `xe_bo_types`, and `xe_vm`; trace payloads expose `bo->flags`, `bo->vm`, `vm->usm.asid`, `xe_vma_start/end/userptr()`, making it the observability surface for BO validation, migrations, bind/unbind, faults, and VM worker retries/failures.
- Risks/study notes: placement names are indexed by caller-provided placement enums, so correctness depends on valid `new_placement`/`old_placement`; VMA traces print inclusive `end = xe_vma_end(vma) - 1`, which is useful when matching GPU VA ranges.

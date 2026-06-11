# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_vm.h

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_vm.h`
- Purpose: public VM API declaration layer.
- Important symbols: validation helpers, context create/get/put/lookup, map/unmap functions, heap/static-data query helpers, firmware memory-context accessor.
- Dependencies: `pvr_rogue_mmu_defs.h`, UAPI heap/query types, forward declarations for device/file/GEM/VM context.
- Integration role: defines the callable surface used by the rest of the driver to manage GPU address spaces and expose heap metadata.
- Risks: opaque `pvr_vm_context` means all semantics are hidden in the implementation; callers must observe refcounting and unmap semantics carefully.
- Study notes: `pvr_find_heap_containing()` is part of the exported API because heap membership is used outside the VM core.

# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_irq.h

Source group: `group-001375-9515705b1532`
Grouped report: `Docs/researches/groups/group-001375-9515705b1532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_irq.h`
- Purpose: public header for DM IRQ management.
- Important symbols: prototypes for init/fini, register/unregister, suspend/resume, HPD init/fini, outbox init, and `amdgpu_dm_set_irq_funcs()`.
- Dependencies: includes `irq_types.h` for DAL/DC IRQ definitions.
- Integration role: consumed by DM initialization, suspend/resume, and hardware-specific IRQ registration code.
- Risks: comments still describe unregister by “handler index”, but implementation unregisters by `irq_source` plus stored handler pointer; that mismatch is worth noticing when reading call sites.
- Study notes: use this header together with `amdgpu_dm_irq.c` to understand what part of the IRQ story is DM-owned versus base-driver-owned.

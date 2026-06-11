# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_memirq_types.h

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_memirq_types.h`
- Purpose: defines the memory layout and storage object for memirq pages.
- Key symbols: `XE_MEMIRQ_STATUS_OFFSET(inst)`, `XE_MEMIRQ_SOURCE_OFFSET(inst)`, `XE_MEMIRQ_ENABLE_OFFSET`, and `struct xe_memirq`.
- Dependencies/configuration: layout is intentionally packed into a single page per instance, with fixed status/source/mask offsets.
- Integration role: shared by allocator/setup/dispatch code.
- Risks/study notes: comments map the offsets to ISR/IIR/IMR semantics, which is the key mental model when reading handler code.

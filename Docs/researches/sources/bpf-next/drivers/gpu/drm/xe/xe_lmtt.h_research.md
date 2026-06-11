# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt.h

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt.h`
- Purpose: public PF-only LMTT API.
- Key symbols: init, HW init/invalidate, per-VF prepare/populate/drop, PT size estimate, and page-size query.
- Dependencies/configuration: real implementation appears only with `CONFIG_PCI_IOV`; otherwise only minimal no-op stubs are provided.
- Integration role: exposes the LMTT control surface without leaking internals.
- Risks/study notes: no stubs are provided here for all helpers, only for basic init/HW init, so callers are expected to be compiled conditionally.

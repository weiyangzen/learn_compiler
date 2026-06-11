# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_pci_test.c

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_pci_test.c`
- Purpose: structural sanity tests for graphics/media IP descriptors and platform PCI descriptors.
- Important symbols: `check_graphics_ip()`, `check_media_ip()`, `check_platform_desc()`.
- Dependencies: parameter generators from `xe_pci.c`, hardware-engine masks and descriptor fields.
- Integration role: lightweight guardrail ensuring descriptor tables only advertise allowed engine classes and sane configuration bounds.
- Risks: catches table-shape errors, not behavioral probe issues.
- Study notes: useful as a concise statement of what engines are legal on graphics vs media IP descriptors.

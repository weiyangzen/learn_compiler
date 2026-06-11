# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_acpi.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_acpi.h`
Public declarations and stubs for ACPI helpers. When `CONFIG_ACPI && CONFIG_X86` is enabled it exposes Optimus/DSM, EDID, and ACPI-video functions; otherwise it provides inert inline fallbacks. Integration role is keeping ACPI-dependent code buildable and feature-gated at compile time.

# Research: sources/bpf-next/drivers/gpu/drm/gma500/opregion.h

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/opregion.h`
- Purpose: conditional public interface for OpRegion support, compiling to no-op stubs when `CONFIG_ACPI` is disabled.
- Key symbols/config: exposes `psb_intel_opregion_{setup,init,fini,enable_asle,asle_intr}`.
- Dependencies/integration/risks: lets callers avoid `#ifdef` noise; no substantive logic beyond ACPI gating.

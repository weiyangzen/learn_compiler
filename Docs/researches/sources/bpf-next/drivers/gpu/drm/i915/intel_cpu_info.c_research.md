# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_cpu_info.c

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_cpu_info.c`
- Purpose: isolates CPU-family matching logic from platform naming to avoid collisions with asm `INTEL_*` identifiers.
- Important symbols: `g8_cpu_ids[]` and `intel_match_g8_cpu()`, with an always-false stub outside `CONFIG_X86`.
- Dependencies/configuration: only meaningful under `CONFIG_X86`; relies on `x86_match_cpu()` and `X86_MATCH_VFM`.
- Integration role: provides a small runtime predicate for CPU-based workarounds unrelated to PCI GPU platform IDs.
- Risks: CPU list is static and needs updating if the workaround scope changes; non-x86 builds silently return false.
- Study notes: this is intentionally narrow. The comment says it exists specifically for “G8 workaround” matching.

# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch.c

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch.c`
- Purpose: PCH type detection and south-display clock-gating initialization.
- Important symbols/config: device ID masks/types, `enum intel_pch` mapping in `intel_pch_type()`, fake south-display detection in `intel_pch_fake_for_south_display()`, virtualized fallback in `intel_virt_detect_pch()`, `intel_pch_detect()`, `intel_pch_init_clock_gating()`.
- Dependencies: PCI ISA bridge scanning, platform feature flags in `display->platform`, MMIO register programming for south display chicken/clock-gate registers.
- Integration role: decides which south-display programming model applies, including fake “same-die PCH” values for DG/MTL/LNL-class platforms, and sets platform-specific clock-gating workarounds.
- Risks: platform identification is table-driven and brittle to new IDs; virtualization heuristics “guess” a PCH from GPU platform when the real bridge is absent; wrong PCH type cascades into incorrect display programming.
- Study notes: separate the problem into detection and per-PCH WA programming. Detection prefers real ISA bridge IDs, then virtualization guesses, then fake same-die PCHs.

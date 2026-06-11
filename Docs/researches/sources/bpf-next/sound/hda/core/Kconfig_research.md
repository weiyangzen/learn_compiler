# Research: sources/bpf-next/sound/hda/core/Kconfig

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/core/Kconfig`
Purpose: core build/config switches for generic HDA support, optional i915/component plumbing, and Intel DSP arbitration helpers.

Important symbols/configuration:
- `SND_HDA_CORE` selects `REGMAP`.
- `SND_HDA_I915` selects `SND_HDA_COMPONENT`.
- `SND_HDA_EXT_CORE` selects `SND_HDA_CORE`.
- `SND_INTEL_DSP_CONFIG` selects ACPI/NHLT/SoundWire ACPI helpers.
- `SND_INTEL_BYT_PREFER_SOF` is a policy knob for Bay/Cherry Trail DSP driver choice.

Dependencies:
- Mostly silent/internal booleans or tristates, with Intel ACPI coupling.

Integration role:
- Controls which core pieces are compiled and whether Intel platforms get DSP-selection logic.

Risks:
- Intel probe behavior in `intel.c` depends on `SND_INTEL_DSP_CONFIG`; this is not just a library toggle.

Study notes:
- `SND_HDA_ALIGNED_MMIO` is a standalone bool used by Tegra/CIX controller code paths.

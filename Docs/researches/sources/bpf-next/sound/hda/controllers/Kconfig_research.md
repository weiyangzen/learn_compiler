# Research: sources/bpf-next/sound/hda/controllers/Kconfig

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/controllers/Kconfig`
Purpose: defines selectable HDA controller frontends.

Important symbols/configuration:
- `SND_HDA_INTEL`: PCI Intel/compatible controller, selects `SND_HDA` and `SND_INTEL_DSP_CONFIG`.
- `SND_HDA_TEGRA`: Tegra platform controller, selects `SND_HDA` and `SND_HDA_ALIGNED_MMIO`.
- `SND_HDA_CIX_IPBLOQ`: CIX platform controller, depends on `ARCH_CIX || COMPILE_TEST`, selects `SND_HDA` and aligned MMIO.
- `SND_HDA_ACPI`: ACPI-described platform controller, selects `SND_HDA`.

Dependencies:
- Mix of PCI, ACPI, and architecture-specific platform dependencies.

Integration role:
- Build-time entry point deciding which controller implementation objects are linked.

Risks:
- `SND_HDA_INTEL` additionally selects DSP-config logic, so probe behavior is coupled to Intel DSP arbitration code.
- Tegra/CIX explicitly require aligned MMIO helpers, reflecting controller register access constraints.

Study notes:
- Help text confirms module names: `snd-hda-intel`, `snd-hda-tegra`, `snd-hda-cix-ipbloq`, `snd-hda-acpi`.

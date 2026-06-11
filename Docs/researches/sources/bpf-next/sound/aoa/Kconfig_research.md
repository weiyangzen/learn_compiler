# Research: sources/bpf-next/sound/aoa/Kconfig

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/aoa/Kconfig`
Top-level Apple Onboard Audio menu. It defines `SND_AOA`, depends on `PPC_PMAC`, selects `SND_PCM`, and includes fabric/codec/soundbus submenus. Integration role is feature gating for the PowerMac-specific AOA stack.

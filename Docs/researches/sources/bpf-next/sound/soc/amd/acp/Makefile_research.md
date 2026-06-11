# Research: sources/bpf-next/sound/soc/amd/acp/Makefile

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/amd/acp/Makefile`
Purpose: build graph for the newer modular AMD ACP common stack.

- Important symbols: common objects (`snd-acp-pcm`, `snd-acp-i2s`, `snd-acp-pdm`, `snd-acp-legacy-common`, `snd-acp-pci`, `snd-amd-acpi-mach`), generation drivers (`snd-acp-renoir`, `snd-acp-rembrandt`, `snd-acp63`, `snd-acp70`), and machine/SoundWire objects.
- Integration role: turns the ACP common Kconfig symbols into discrete modules and defines which source files compose each.
- Dependencies: mirrors `sound/soc/amd/acp/Kconfig`; `snd-acp-legacy-mach` includes `acp3x-es83xx/acp3x-es83xx.o` as part of the module.
- Risks: module boundaries are nontrivial; symbol providers like `snd-soc-acpi-amd-match.o` and namespace exports matter for linkage.
- Study notes: useful for seeing that `acp-i2s.c` is not a standalone driver but a library-style piece linked into larger ACP modules.

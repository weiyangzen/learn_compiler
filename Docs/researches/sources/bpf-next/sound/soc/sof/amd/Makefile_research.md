# Research: sources/bpf-next/sound/soc/sof/amd/Makefile

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/Makefile`
- Purpose: build recipe for AMD ACP common code and per-generation PCI/platform wrappers.
- Important build groups: `snd-sof-amd-acp-y` is the shared runtime stack; optional `acp-probes.o` is added with `CONFIG_SND_SOC_SOF_ACP_PROBES`.
- Per-platform modules: Renoir, Rembrandt, Vangogh, ACP6.3, ACP7.0 each package a PCI shim plus a platform-specific DAI/ops file.
- Integration role: shared module exports the common symbol namespace consumed by generation-specific wrappers.
- Risks/study notes: per-generation modules are thin veneers; most functional behavior lives in the shared `snd-sof-amd-acp.o`.

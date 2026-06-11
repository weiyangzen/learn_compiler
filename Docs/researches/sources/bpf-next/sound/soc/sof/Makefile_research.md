# Research: sources/bpf-next/sound/soc/sof/Makefile

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/Makefile`
- Purpose: object composition for SOF core, IPC3/IPC4 feature sets, client/debug modules, utilities, and vendor subdirectories.
- Important build logic: `snd-sof-y` defines core objects; IPC-specific objects are appended conditionally; `snd-sof-utils.o` and `snd-sof-nocodec.o` are separate modules.
- Debug/client modules: builds flood-test, message injector, kernel injector, and probes client modules behind config flags; probe helpers are IPC-version-extended.
- Integration role: ties Kconfig selections to loadable kernel modules and subdirectory recursion for Intel/AMD/i.MX/MediaTek/Xtensa.
- Risks/study notes: client/probe functionality depends on both core SOF and client/probe configs; `snd-sof-utils.o` is always built with `CONFIG_SND_SOC_SOF`, separate from `snd-sof.o`.

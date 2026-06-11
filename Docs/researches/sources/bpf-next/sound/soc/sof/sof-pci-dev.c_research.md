# Research: sources/bpf-next/sound/soc/sof/sof-pci-dev.c

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/sof/sof-pci-dev.c`
- Purpose: PCI transport entrypoint for SOF, handling BAR enablement, file-path/profile overrides, DMI quirks, community-key selection, runtime PM setup, and handoff to `snd_sof_device_probe()`.
- Important symbols/config: deprecated module params override firmware/lib/topology paths and IPC type; `sof_tplg_table[]` applies DMI-based topology filename quirks; `community_key_platforms[]` selects `"community"` firmware path postfix on specific systems.
- Dependencies/integration/risks: depends on PCI managed resource helpers, DMI, SOF device descriptors, and runtime PM. Visible risks: many platform behaviors are driven by mutable global module params and DMI side effects, so reproduceability depends on machine identity and boot parameters.

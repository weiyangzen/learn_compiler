# Research: sources/bpf-next/sound/soc/sof/Kconfig

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/Kconfig`
- Purpose: top-level Kconfig for SOF core, transport enumeration, IPC families, developer/debug features, and per-vendor subtrees.
- Important configuration: `SND_SOC_SOF_TOPLEVEL` gates the menu; `SND_SOC_SOF_{PCI,ACPI,OF}` control discovery backends; `SND_SOC_SOF` is hidden and selected by platform drivers; `SND_SOC_SOF_IPC3`/`IPC4` mark supported protocol implementations.
- Debug/developer controls: strict ABI checks, newer-IPC fallback, nocodec modes, probe workqueue forcing, trace/debugfs/IPC flood/injector options, retain-DSP-context, verbose IPC.
- Integration role: drives which objects build in `sof/Makefile`, which helper modules appear as client devices, and whether debug client modules can exist.
- Risks/study notes: many options are intentionally non-user-selectable and rely on `select`; `ALLOW_FALLBACK_TO_NEWER_IPC_VERSION` materially changes firmware/profile resolution behavior in `fw-file-profile.c`.

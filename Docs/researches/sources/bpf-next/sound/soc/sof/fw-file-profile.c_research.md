# Research: sources/bpf-next/sound/soc/sof/fw-file-profile.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/fw-file-profile.c`
- Purpose: resolve firmware/topology paths and IPC type, validate files, and implement IPC-version fallback policy.
- Important symbols: `sof_create_ipc_file_profile()`, `sof_file_profile_for_ipc_type()`, `sof_test_firmware_file()`, `sof_test_topology_file()`.
- Dependencies: firmware loader, SOF ext-manifest magic numbers for IPC3 vs IPC4, platform descriptor defaults, config flag `SND_SOC_SOF_ALLOW_FALLBACK_TO_NEWER_IPC_VERSION`.
- Integration role: converts user/platform overrides plus descriptor defaults into an effective load profile consumed by `core.c`, and may adjust IPC type based on actual firmware file magic.
- Risks/study notes: firmware existence and magic are only checked when generic loaders are used; fallback search order changes substantially with the newer-IPC fallback config.

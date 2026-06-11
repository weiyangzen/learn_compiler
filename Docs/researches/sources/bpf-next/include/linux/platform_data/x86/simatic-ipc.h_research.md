# Research: sources/bpf-next/include/linux/platform_data/x86/simatic-ipc.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/x86/simatic-ipc.h`
Purpose: DMI parsing helpers and station-ID constants for Siemens SIMATIC IPC. Key symbols: DMI type/group/entry constants, `enum simatic_ipc_station_ids`, `simatic_ipc_get_station_id()`, and `simatic_ipc_find_dmi_entry_helper()`. Depends on DMI APIs and the base header; integration role is extracting platform identity from OEM DMI entries. Risks/study: header contains real parsing code over raw DMI bytes, so length checks and packed layout are relevant.

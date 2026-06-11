# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/debug.c

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/debug.c`
- Purpose: debugfs helpers and firmware-memory dump generation.
- Important symbols: `brcmf_debug_create_memdump()` allocates a combined buffer, optionally prepends event/crash payload, pulls RAM contents through bus ops, and publishes via `dev_coredumpv`; `brcmf_debugfs_add_entry()` creates seqfile debugfs entries under the wiphy debugfs dir.
- Dependencies: requires bus hooks `brcmf_bus_get_ramsize()` and `brcmf_bus_get_memdump()`, plus kernel debugfs/devcoredump APIs.
- Integration role: supports crash triage and debugfs visibility used from `core.c` and `feature.c`.
- Risks/study notes: memdump size is entirely driven by bus-reported RAM size; a wrong RAM size from chip setup would inflate allocations or truncate dumps.

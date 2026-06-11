# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/sec2.h

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/sec2.h`
Message/command ABI for SEC2 firmware, again focused on init and ACR bootstrap. It includes base and v1 init messages plus v0/v1 bootstrap command/message variants and unit IDs that changed across protocol versions. Integration role is host-driver/SEC2 IPC contract; risk is multiple near-identical versions with unknown fields (`unkn*`) that callers must preserve precisely.

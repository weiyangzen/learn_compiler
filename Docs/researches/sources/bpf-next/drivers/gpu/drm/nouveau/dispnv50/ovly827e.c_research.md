# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly827e.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly827e.c`
Fermi-era overlay backend extending 507e. It replaces image programming with `NV827E`, adds explicit notifier reset/wait routines that poll a BO notification slot, and broadens format support with `DRM_FORMAT_XBGR2101010`. Integration role: same plane lifecycle as 507e, but using a different hardware class and notifier ABI; risk is busy-wait timing logic and the same dual-`PITCH` field packing pattern.

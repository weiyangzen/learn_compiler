# Research: sources/bpf-next/include/drm/drm_privacy_screen_machine.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_privacy_screen_machine.h`
Purpose: static machine-specific lookup table plumbing that maps consumer device/connector IDs to provider names. Important symbols: `drm_privacy_screen_lookup`, add/remove helpers, and x86-only init/exit hooks behind `CONFIG_DRM_PRIVACY_SCREEN && CONFIG_X86`. Dependencies: `list_head` only here. Integration role: platform glue for cases where privacy-screen discovery is not self-describing; risks are stale device/connector name matching and architecture-specific assumptions. Study notes: useful when tracing how a consumer finds a provider without firmware links.

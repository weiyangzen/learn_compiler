# Research: sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_bmc.c

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_bmc.c`
Purpose: synchronizes scanout changes with a remote BMC by manipulating DAC GPIO/spare registers before and after modesets. Important symbols: `mgag200_bmc_stop_scanout()` and `mgag200_bmc_start_scanout()`, plus polling on `MGA1064_SPAREREG`. Dependencies/integration: called from the BMC-aware VGA encoder helpers; depends on DAC register macros from `mgag200_drv.h`. Risks/study notes: timeouts are mostly silent beyond early return; the handshake is hardware/protocol-specific and uses undocumented bit semantics in comments rather than typed abstractions.

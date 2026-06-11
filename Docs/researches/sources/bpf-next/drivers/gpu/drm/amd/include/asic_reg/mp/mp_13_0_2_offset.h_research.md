# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_2_offset.h

Source group: `group-001503-6feb3dbd22fa`
Grouped report: `Docs/researches/groups/group-001503-6feb3dbd22fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_2_offset.h`
Purpose: register-offset definitions for MP/SMU IP version `13.0.2`. This is another numeric map header, with a layout that differs noticeably from `13.0.0`.

Important symbols/configuration: `mp_SmuMp0_SmnDec` is expanded here, exposing `regMP0_SMN_C2PMSG_32..127` at `0x0060..0x00bf` plus `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL`. `regMP1_FIRMWARE_FLAGS` remains at `0xbee009`. `mp_SmuMp1_SmnDec` is smaller than in `13.0.0`: it exposes `regMP1_SMN_C2PMSG_32..103`, `IH_*`, `FPS_CNT`, and only `EXT_SCRATCH0..7` in the visible excerpt. All visible `BASE_IDX` values are `0`.

Dependencies/integration role: this file is the offset layer for one specific hardware stepping. It would be used by code that selects register layouts by IP version, then combines offsets with separate field-mask definitions.

Risks: the biggest hazard is assuming `13.0.0` and `13.0.2` are interchangeable. In this prompt alone, mailbox ranges move between MP0 and MP1, and the auxiliary register surface for MP1 is reduced. Any driver logic hardcoded to the wrong variant would read or write different hardware locations.

Study notes: compared with `13.0.0`, this file makes MP0 the larger mailbox block and trims MP1’s visible scratch area. Since only offsets are present here, field semantics must come from a separate mask header, not from this file itself.

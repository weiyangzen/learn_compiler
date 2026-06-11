# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e63m0-dsi.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e63m0-dsi.c`
- Purpose: DSI transport adapter for the shared `s6e63m0` core. It provides 1-byte DCS reads and chunked DCS writes over MIPI DSI, then delegates all panel logic to `s6e63m0_probe()`/`remove()`.
- Important symbols/config: `s6e63m0_dsi_dcs_write()` is the important transport quirk: writes more than 15 data bytes by resending the command with `MCS_GLOBAL_PARAM` offsets; probe configures 2-lane RGB888 DSI with explicit HS/LP rates and video burst mode.
- Dependencies/integration/risks: tightly coupled to `panel-samsung-s6e63m0.[ch]`. The chunking logic is transport-specific and likely mirrors controller limits; it is the main ABI-relevant detail here. If the underlying panel command format changes, the global-parameter continuation behavior is the first place to audit.

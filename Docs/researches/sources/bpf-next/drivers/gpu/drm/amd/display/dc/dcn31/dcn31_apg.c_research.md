# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_apg.c

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_apg.c`
- Purpose: DCN31 APG control for DisplayPort audio packet generation/reset.
- Important symbols: `apg31_enable()` hard-resets APG using `APG_RESET`/`APG_RESET_DONE` handshakes, then sets `APG_ENABLE`. `apg31_disable()` clears `APG_ENABLE`. `apg31_se_audio_setup()` forces DP stream ID 0, enables all old-style channel pairs via `APG_DBG_AUDIO_CHANNEL_ENABLE=0xFF`, and disables forced memory power-off.
- Dependencies/integration: Implements the local `struct apg_funcs` defined in `dcn31_apg.h`, using `audio_info` only as a non-null guard.
- Risks/study notes: APG reset waits are fixed at 10 retries. Audio setup ignores `az_inst`, reflecting DP’s single-stream restriction but also making the API wider than implementation needs.

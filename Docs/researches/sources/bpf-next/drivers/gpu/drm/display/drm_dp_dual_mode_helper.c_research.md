# Research: sources/bpf-next/drivers/gpu/drm/display/drm_dp_dual_mode_helper.c

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/display/drm_dp_dual_mode_helper.c`
- Purpose: helper library for DP dual-mode (DP++) adapters and LSPCON devices over the DDC/I2C path.
- Important symbols/config: `drm_dp_dual_mode_read()`/`write()` abstract adapter register I/O; detection logic reads HDMI ID and adaptor ID to classify type1/type2/LSPCON; helpers expose max TMDS clock and TMDS output enable state; LSPCON mode helpers read/write mode registers with retry/timeout loops.
- Dependencies/integration/risk/study notes: depends on I2C and DRM logging; integration role is utility code for DP++ source drivers deciding limits and controlling adapter behavior; risks include ambiguous detection for some type1/native-HDMI cases, retries/workarounds needed for flaky hardware, and write-read verification loops for low-power LSPCON behavior.

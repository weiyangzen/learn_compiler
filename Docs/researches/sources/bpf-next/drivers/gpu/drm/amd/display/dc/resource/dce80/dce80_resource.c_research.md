# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce80/dce80_resource.c

Source group: `group-001440-ae73909db134`
Grouped report: `Docs/researches/groups/group-001440-ae73909db134_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce80/dce80_resource.c`
- Purpose: implements DCE8.x resource pools (`dce80`, `dce81`, `dce83`) with mostly the same architecture as DCE6.x but updated caps, timing-generator offsets, FP16 plane support, and DCE8-specific register tables.
- Important symbols/config: `res_cap`, `res_cap_81`, `res_cap_83` capture family differences; `debug_defaults` and `config_defaults` appear here but not in DCE6; `link_enc_feature` still caps HDMI at 297 MHz while enabling HBR2/TPS3.
- Dependencies: relies on DCE8 constructors (`dce80_timing_generator_construct`, `dce80_hw_sequencer_construct`) and shared DCE object constructors for mem input, stream encoder, AUX/I2C, ABM/DMCU, with generic validation borrowed from `dce100_resource.c`.
- Integration role: keeps the older “resource pool of independent blocks” pattern, adds SW I2C per DDC like DCE6, preserves VGA/analog encoder handling, and configures DP clock-sharing to be disabled.
- Risks: like DCE6, the three constructor variants are largely duplicated; DCE83’s PLL setup is especially constrained and changes depending on whether an external DP clock exists; stream/link encoder arrays include trailing special/zero slots, so engine-id assumptions matter.
- Study notes: compare against DCE6 to isolate what changed in DCE8: better plane format support, different timing-generator `dmif` offsets, and the appearance of explicit debug/check defaults.

# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn42/dcn42_init.c

Source group: `group-001430-beb7b74d5f37`
Grouped report: `Docs/researches/groups/group-001430-beb7b74d5f37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn42/dcn42_init.c`
- Purpose: binds DCN4.2 behavior into the core function tables.
- Important symbols/configuration: `dcn42_funcs`, `dcn42_private_funcs`, `dcn42_hw_sequencer_init_functions`. Many hooks still point to DCN4.01 functions; DCN4.2 overrides init, power-down-on-boot, bandwidth prepare/optimize, stereo, hardware release, DMUB locking, PG control, MPCC update, CM histogram, and some root-clock/private helpers.
- Dependencies: combines implementations from DCE110, DCN10/20/21/30/31/32/314/35, plus DCN4.01 and DCN4.2 modules. The table clearly shows DCN4.2 leans on older non-sequence paths more than DCN4.01 does.
- Integration role: authoritative feature map for DCN4.2. It reveals that direct plane enable/disable is upgraded to DCN35 implementations, while several sequence-based DCN4.01 hooks are not installed here. It also shows where driver PG enters through `hw_block_power_up/down`, `root_clock_control`, and block-calculation callbacks.
- Risks: table mismatches are especially easy here because DCN4.2 mixes reused DCN4.01 code with newer DCN35/DCN314 helpers. The absence of some DCN4.01 sequence hooks in this table means behavior differences may be subtle and distributed.
- Study notes: compare against `dcn401_init.c` to see the generation jump. The differences in `disable_plane`, `set_drr`, `set_static_screen_control`, power-release path, and PG callbacks are the highest-value lines.

# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn301/dcn301_panel_cntl.c

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn301/dcn301_panel_cntl.c`
- Purpose: DCN301 panel/backlight control using direct register access rather than DMUB messaging.
- Important symbols: `dcn301_get_16_bit_backlight_from_pwm()` reconstructs a normalized 16-bit backlight level from PWM period/count fields. `dcn301_panel_cntl_hw_init()` restores cached PWM registers when BIOS left invalid values, enables PWM output, unlocks group registers, and returns current brightness. `dcn301_is_panel_backlight_on()`, `dcn301_is_panel_powered_on()`, and `dcn301_store_backlight_level()` expose state/cache helpers.
- Dependencies/integration: Depends on `panel_cntl` base callbacks, `dce_panel_cntl` register layout, `reg_helper.h`, and stored register cache fields on `panel_cntl`.
- Risks/study notes: Several hardware assumptions are embedded: `BL_PWM_CNTL==0/1` means broken BIOS state, `bl_int_count==0` means 16 bits, `bl_period==0` is coerced to `0xFFFF`. Arithmetic and bitmasking are sensitive to register encoding width.

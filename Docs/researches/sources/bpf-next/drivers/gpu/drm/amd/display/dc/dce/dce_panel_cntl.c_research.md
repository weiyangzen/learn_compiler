# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_panel_cntl.c

Source group: `group-001391-3c7e0459a6bb`
Grouped report: `Docs/researches/groups/group-001391-3c7e0459a6bb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_panel_cntl.c`
- Purpose: panel/backlight control implementation around PWM registers and panel power-sequencing state.
- Important symbols: `dce_get_16_bit_backlight_from_pwm`, `dce_panel_cntl_hw_init`, `dce_is_panel_backlight_on`, `dce_is_panel_powered_on`, `dce_driver_set_backlight`, and `dce_panel_cntl_construct`.
- Dependencies/integration: depends on `panel_cntl.h`, `dce_panel_cntl.h`, `atom.h`, register helpers, and display core types. It exposes a `panel_cntl_funcs` table to the generic panel control abstraction.
- Visible behavior: `hw_init` restores cached PWM state if BIOS left registers inconsistent, asserts driver ownership through `BIOS_SCRATCH_2`, enables PWM output, unlocks PWM group registers, and returns the current backlight level. Backlight writes use lock/update-pending sequencing.
- Risks: the file assumes one `pwrseq_inst` path in constructor (`base.pwrseq_inst = 0`) regardless of `init_data->inst`. PWM math depends on bit-count/register encoding being correct; if BIOS programs odd values, the recovery path falls back to hardcoded defaults.
- Study notes: this file is stateful through `stored_backlight_registers`; suspend/resume or firmware handoff bugs are likely to show up here first.

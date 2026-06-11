# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-atna33xc20.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-atna33xc20.c`
- Purpose: eDP panel driver for Samsung ATNA33XC20 where the panel cannot use `panel-simple` because it needs strict runtime-PM-managed power sequencing, HPD handling, and delayed EL_ON3 control.
- Important symbols/config: `struct atana33xc20_panel` tracks regulator, AUX, HPD GPIO/flags, cached EDID, and multiple `ktime_t` timestamps; `atana33xc20_suspend()/resume()` implement T12/HPD timing; `enable()/disable()` control `el_on3_gpio` with the documented “must power-cycle before next enable” rule; `get_modes()` runtime-resumes and reads EDID over DP AUX/DDC.
- Dependencies/integration/risks: integrates through `drm_dp_aux_bus`, `dp_aux_ep_driver`, runtime PM, optional GPIO HPD or controller HPD callback, and optional DP AUX backlight registration. Main risk is sequencing fragility: the code enforces several vendor timing notes, and violating disable→unprepare→prepare→enable ordering can leave backlight dead. Error handling around `pm_runtime_get_sync()` in `get_modes()` is light, so PM failures could leak odd states.

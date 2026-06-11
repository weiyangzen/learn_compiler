# Research: sources/bpf-next/drivers/media/i2c/s5c73m3/s5c73m3-ctrls.c

Source group: `group-002149-7550e2e488d0`
Grouped report: `Docs/researches/groups/group-002149-7550e2e488d0_research.md`

## `sources/bpf-next/drivers/media/i2c/s5c73m3/s5c73m3-ctrls.c`
- Purpose: V4L2 control implementation for `S5C73M3`, translating standard controls into ISP commands.
- Important symbols/config:
  - AF status polling via `s5c73m3_get_af_status()` and volatile control hook `s5c73m3_g_volatile_ctrl()`.
  - Command translators for white balance, exposure/metering, AF, contrast/saturation/sharpness, ISO, stabilization, JPEG quality, scene mode, flicker mode, and 3A lock.
  - `s5c73m3_init_controls()` builds a large clustered control set and assigns it to `state->sensor_sd.ctrl_handler`.
- Dependencies/integration:
  - Calls back into `s5c73m3_read()` and `s5c73m3_isp_command()` from `core.c`.
  - Uses constants from `s5c73m3.h` for all firmware commands.
- Risks:
  - Control side effects depend on `state->power`; writes are deferred silently while unpowered.
  - `s5c73m3_set_auto_focus()` has nontrivial logic around `is_new` flags and clustered controls; regressions here will be hard to diagnose.
  - Several mappings assume V4L2 menu ordering matches the lookup tables exactly.
- Study notes:
  - The file is mostly policy/mapping, not transport.
  - Compare each control handler with its corresponding `COMM_*` register definitions in `s5c73m3.h`.

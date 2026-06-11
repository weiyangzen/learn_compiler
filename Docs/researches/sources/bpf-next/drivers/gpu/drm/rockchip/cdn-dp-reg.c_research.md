# Research: sources/bpf-next/drivers/gpu/drm/rockchip/cdn-dp-reg.c

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/cdn-dp-reg.c`
- Purpose: low-level Cadence DP firmware mailbox and register programming layer, covering firmware load, DPCD access, link training, stream/video setup, and audio programming.
- Important symbols: `cdn_dp_mailbox_*()`, `cdn_dp_dpcd_read()/write()`, `cdn_dp_load_firmware()`, `cdn_dp_set_firmware_active()`, `cdn_dp_set_host_cap()`, `cdn_dp_train_link()`, `cdn_dp_config_video()`, `cdn_dp_audio_config()/mute()/stop()`.
- Integration role: provides the hardware transaction primitives consumed by `cdn-dp-core.c`; this file is effectively the device firmware ABI wrapper.
- Dependencies: MMIO, polling helpers, DP helper macros, clock/reset APIs, and all register/opcode definitions from `cdn-dp-reg.h`.
- Notable behavior: mailbox messages carry module/opcode/length headers and are validated on receive before payload is consumed; video config computes transfer unit size and valid symbols dynamically from mode clock, bpp, lanes, and trained link rate.
- Risks: mailbox protocol errors are fatal to almost every operation; timeouts are long and synchronous. TU calculation in `cdn_dp_config_video()` is hardware-sensitive and easy to regress. Firmware header validation only checks total size equality, not deeper structural integrity.
- Study notes: this is the best file for understanding the controller’s real programming model; most exported helpers are thin wrappers around mailbox commands with specific packet layouts.

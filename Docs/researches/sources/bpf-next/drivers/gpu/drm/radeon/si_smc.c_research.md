# Research: sources/bpf-next/drivers/gpu/drm/radeon/si_smc.c

Source group: `group-001797-8e9ccbf2c39f`
Grouped report: `Docs/researches/groups/group-001797-8e9ccbf2c39f_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/si_smc.c`
- Purpose: low-level SMC transport layer for SI GPUs. It loads SMC firmware, reads/writes SMC SRAM, controls SMC reset/clock/start state, and sends mailbox messages to the microcontroller.
- Important symbols/configuration: `si_copy_bytes_to_smc()` is the core buffered SRAM writer; `si_load_smc_ucode()` handles old/new firmware header formats; `si_send_msg_to_smc()` and `si_wait_for_smc_inactive()` provide mailbox/polling primitives; `si_start_smc()`, `si_reset_smc()`, `si_start_smc_clock()`, and `si_stop_smc_clock()` manage execution state.
- Dependencies: uses firmware infrastructure (`linux/firmware.h`), Radeon core types, SMC message enums from `ppsmc.h`, firmware header definitions from `radeon_ucode.h`, and SI SMC register/macros from `sislands_smc.h`. It relies on `rdev->smc_fw`, `rdev->usec_timeout`, and `rdev->smc_idx_lock`.
- Integration role: this is the mechanism layer underneath `si_dpm.c`. Every higher-level DPM operation that uploads tables, reads firmware header offsets, or toggles CAC/fan/ULV states ultimately goes through these helpers.
- Risks: SMC SRAM is treated as big-endian, so byte packing/RMW logic is correctness-critical; address writes are only range-checked against the passed `limit`, so callers must provide valid table bounds; message polling returns raw firmware responses with minimal diagnostics, making higher-level failures hard to localize.
- Study notes: this file is the best entry point for understanding the SMC contract. Once `si_copy_bytes_to_smc()` and `si_send_msg_to_smc()` are clear, the table-population code in `si_dpm.c` becomes much easier to follow.

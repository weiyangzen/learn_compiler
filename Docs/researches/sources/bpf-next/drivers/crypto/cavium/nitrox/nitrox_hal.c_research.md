# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_hal.c

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_hal.c`
- Purpose: hardware bring-up/configuration sequences for EMU, packet rings/ports, AQM, NPS, POM, RNG, EFL, BMI/BMO, LBC, PF/VF mode, and hardware info discovery.
- Important symbols/config: `nitrox_config_*` family, reset/enable helpers for rings/ports, `invalidate_lbc`, `config_nps_core_vfcfg_mode`, `nitrox_get_hwinfo`, and PF↔VF mailbox interrupt enable helpers.
- Dependencies/integration/risk: depends on the CSR unions/macros and `nitrox_device` queue/hardware state. Risks: many polling loops ignore timeout exhaustion beyond falling through, part-name synthesis only covers a few core-count combinations, and these routines assume PF-mode ownership of global device state.

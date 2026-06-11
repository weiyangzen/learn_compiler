# Research: sources/bpf-next/drivers/thermal/sprd_thermal.c

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/sprd_thermal.c`
- Purpose/integration: Spreadtrum/Unisoc thermal controller driver with per-sensor thermal zones, efuse-based calibration from nvmem cells, threshold programming for hardware overheat protection, and explicit startup polling before first reads.
- Key points/risks/study: Main pieces are `sprd_thermal_data/sensor`, variant constants (`ideal_k`, `ideal_b`), calibration readers (`thm_sign_cal`, `thm_ratio_cal`, `sen_delta_cal`), linear raw/temp conversion helpers, and enable/ready flows (`sprd_thm_set_ready()`, `sprd_thm_wait_temp_ready()`). Risks: calibration comment/defaults do not match the implemented offset formula (`64` in comment/default, but code uses `(dt_offset - 128) * 250`), no IRQ handler is registered despite interrupt enable, and `nr_sensors` comes from child count while child `reg` values are trusted for array placement.

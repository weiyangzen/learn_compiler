# Research: sources/bpf-next/drivers/thermal/st/st_thermal.h

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/st/st_thermal.h`
- Purpose/integration: Public internal header for STi thermal core/backends; defines regfield IDs, sensor power states, backend ops contract, compat data, and shared sensor state.
- Key points/risks/study: The key integration surface is `struct st_thermal_sensor_ops` and `struct st_thermal_compat_data`; backends are expected to provide regmap init, power control, optional IRQ setup, and regfield allocation beyond the common `DCORRECT/OVERFLOW/DATA`. Study note: comments still mention older names like `do_memmap_regmap`/`register_irq`, but actual function pointer names are `regmap_init` and `register_enable_irq`.

# Research: sources/bpf-next/drivers/input/rmi4/rmi_f3a.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_f3a.c`
- Purpose: RMI Function 3A GPIO button driver, similar in role to F30 but simpler.
- Important symbols: `struct f3a_data` stores GPIO count, state buffer, mapping, and optional F03 link; `rmi_f3a_initialize()` reads Query0/Query1 and Ctrl1 to identify input GPIOs; `rmi_f3a_map_gpios()` assigns Linux button codes; `rmi_f3a_attention()` reports button changes.
- Dependencies: core RMI reads, shared input device, platform `gpio_data`, optional F03 passthrough button overwrite hooks.
- Integration role: maps another Synaptics GPIO/button function into key events or trackstick passthrough button overrides.
- Risks: `rmi_f3a_report_button()` only checks `data_regs[0] & BIT(button)`, so visible code only decodes the first 8 GPIOs even though `gpio_count` can be much larger; mapping logic again caps at `TRACKSTICK_RANGE_END`.
- Study notes: compare with F30 to see the same trackstick-button pattern without the more complex control-block layout code.

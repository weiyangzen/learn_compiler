# Research: sources/bpf-next/drivers/macintosh/windfarm_lm75_sensor.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_lm75_sensor.c`
- Purpose: exposes LM75/DS1775 temperature sensors as Windfarm sensors, with lazy chip initialization on first read.
- Key symbols: `struct wf_lm75_sensor`, `wf_lm75_get()`, `wf_lm75_probe()`. First read clears the shutdown bit in config register 1, then waits 200 ms.
- Dependencies/integration: I2C SMBus access, OF `hwsensor-location` naming, and Windfarm sensor registration. Output is fixed-point temperature (`data << 8`).
- Risks/study notes: `ds1775` is detected and stored but not used to change the read/convert path. Only a hardcoded set of location strings is accepted, so unsupported boards silently lose this sensor. Error handling trusts SMBus return widths and does not distinguish sensor fault states.

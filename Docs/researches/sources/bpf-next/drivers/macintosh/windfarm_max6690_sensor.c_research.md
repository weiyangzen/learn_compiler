# Research: sources/bpf-next/drivers/macintosh/windfarm_max6690_sensor.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_max6690_sensor.c`
- Purpose: exposes MAX6690 external ambient temperature as a Windfarm sensor.
- Key symbols: `wf_max6690_get()`, `MAX6690_EXTERNAL_TEMP`, location-to-name mapping for `"backside-temp"`, `"north-bridge-temp"`, and `"gpu-temp"`.
- Dependencies/integration: I2C SMBus byte reads, OF `hwsensor-location`, Windfarm sensor registration.
- Risks/study notes: internal temperature exists in hardware but is not exported. Probe success depends entirely on a small set of location strings. Firmware is assumed to initialize the chip.

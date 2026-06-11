# Research: sources/bpf-next/drivers/comedi/drivers/comedi_test.c

Source group: `group-001203-fc8c8c9a8d5e`
Grouped report: `Docs/researches/groups/group-001203-fc8c8c9a8d5e_research.md`

## `sources/bpf-next/drivers/comedi/drivers/comedi_test.c`
- Purpose: synthetic Comedi driver that generates deterministic waveform AI data, loopback AO behavior, and modeled DIO wiring; supports both manual attach and auto-configured virtual-device mode.
- Important symbols/configuration: module params `noauto`, `amplitude`, `period` control auto-mode. `waveform_private` holds AI/AO timers, waveform timing, command pacing, and AO loopback state. Waveforms are implemented by `fake_sawtooth()`, `fake_squarewave()`, and `fake_flatline()`.
- Dependencies: Comedi core, kernel timers, ktime/jiffies, class/device registration for auto-created device node.
- Integration role: test backend rather than hardware driver. It exercises Comedi command paths, timing constraint reporting, async buffers, `inttrig`, and DIO config semantics without external hardware.
- Risks: timer-based scheduling is microsecond-rounded and explicitly not RT-priority capable. AO command processing can drop intermediate scans intentionally to keep up. AI/AO “hardware” is purely modeled, so it is good for API/path testing but not for validating electrical assumptions.
- Study notes: this file is valuable for understanding Comedi command implementations. Follow `waveform_ai_cmdtest()`/`waveform_ai_cmd()`/`waveform_ai_timer()` and the analogous AO trio; the DIO model is also intentionally nontrivial, simulating open-collector wiring between paired channels.

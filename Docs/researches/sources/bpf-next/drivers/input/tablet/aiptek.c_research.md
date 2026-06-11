# Research: sources/bpf-next/drivers/input/tablet/aiptek.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/tablet/aiptek.c`
- Purpose: large USB tablet driver for Aiptek HyperPen-family devices with runtime-programmable behavior and rich sysfs controls.
- Important symbols/config: `struct aiptek` holds USB transport, feature discovery, current/new settings, jitter state, macro-key tracking, and diagnostics; `aiptek_irq()` decodes six different report types; `aiptek_command/query/program_tablet()` implement HID control transfers to configure/report capabilities; many sysfs attributes stage changes into `newSetting` and commit on `execute`.
- Dependencies/integration: USB HID-class control messaging plus interrupt URB input reporting; driver exports a custom sysfs group via `usb_driver.dev_groups`; build/runtime parameters `programmableDelay` and `jitterDelay` seed device defaults.
- Risks/study notes: state machine is complex and highly device-specific; settings written via sysfs are not active until `execute`; initialization retries multiple programming delays and treats `ABS_X > 0` as a “sane response” heuristic; report parsing mixes absolute/relative modes, synthetic tilt/wheel injection, and macro key latching.

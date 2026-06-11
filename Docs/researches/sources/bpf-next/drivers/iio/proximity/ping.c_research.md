# Research: sources/bpf-next/drivers/iio/proximity/ping.c

Source group: `group-001961-fe2450965356`
Grouped report: `Docs/researches/groups/group-001961-fe2450965356_research.md`

## `sources/bpf-next/drivers/iio/proximity/ping.c`
- Purpose: single-GPIO platform IIO driver for Parallax PING/LaserPING distance sensors, measuring echo pulse width by switching one GPIO between output-trigger and input-IRQ roles.
- Important symbols/config: `struct ping_cfg` differentiates classic PING and LaserPING timing/error handling; `ping_read()` emits the trigger pulse, flips the GPIO to input, requests a transient IRQ, timestamps rising/falling edges, then converts pulse width to millimeters.
- Dependencies/integration: matched by `"parallax,ping"` and `"parallax,laserping"`; depends on a non-sleeping GPIO and on-demand IRQ conversion via `gpiod_to_irq`; exposes one IIO distance channel with raw and fixed 1 mm scale.
- Risks/study notes: requesting/freeing the IRQ on every sample is simple but expensive and race-prone; there is no temperature compensation beyond a fixed 20°C speed-of-sound constant; LaserPING-specific error codes are decoded from pulse-width ranges and surfaced only as `-EIO` plus debug logs.

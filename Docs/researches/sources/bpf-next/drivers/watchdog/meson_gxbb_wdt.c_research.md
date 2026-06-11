# Research: sources/bpf-next/drivers/watchdog/meson_gxbb_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/meson_gxbb_wdt.c`
- Purpose/integration: Amlogic Meson GXBB/T7 watchdog driver with per-compatible reset-bit parameters and a 1 ms timebase programmed from the clock divider.
- Key symbols/dependencies: `CTRL`, `TCNT`, and `RSET` registers implement enable, timeout setup, and keepalive; per-SoC `wdt_params.rst` selects which reset-control bit to set in `CTRL`.
- Risks/study notes: If hardware is already running, probe preserves that fact and extends timeout to the maximum before reconfiguring timebase; `max_hw_heartbeat_ms` equals the raw setup field width, so very large user timeouts depend on watchdog-core handling; there is no explicit restart op, only start/stop/ping.

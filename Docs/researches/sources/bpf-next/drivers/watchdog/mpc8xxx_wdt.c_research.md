# Research: sources/bpf-next/drivers/watchdog/mpc8xxx_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/mpc8xxx_wdt.c`
- Purpose/integration: Freescale/NXP MPC8xxx watchdog driver for several PowerPC families, using OF matching, big-endian register access, and watchdog-core ops for start/ping only.
- Key symbols/dependencies: `SWCRR/SWSRR` are the critical registers, with service sequence `0x556c/0xaa39`; per-compatible `mpc8xxx_wdt_type` supplies prescaler, whether hardware must already be enabled, and reset-status-mask decoding.
- Risks/study notes: Hardware can often only be enabled or disabled once after power-on, so the driver intentionally omits `.stop`; effective timeout is converted into a 16-bit `swtc` based on system frequency and prescaler, and `min_timeout` is later derived from the programmed heartbeat window; if firmware left it enabled, probe immediately starts servicing it.

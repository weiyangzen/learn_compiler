# Research: sources/bpf-next/drivers/watchdog/sbsa_gwdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/sbsa_gwdt.c`
- Purpose/integration: watchdog-core driver for ARM SBSA generic watchdog, supporting both single-stage reset mode and two-stage panic-then-reset mode via module param `action`.
- Key symbols/config: control and refresh frames are separate MMIO resources; WOR register width depends on architecture version (`v0` 32-bit, `v1` 48-bit); `sbsa_gwdt_get_version()` also detects a MediaTek implementation needing the WS0-race workaround.
- Risks/study notes: visible comments explain a real keepalive race when `action=0`; in single-stage mode effective timeout is `2 * WOR`, so driver halves programmed WOR and doubles max heartbeat; bootstatus comes from `WCS_WS1`, and suspend/resume explicitly stop/start active hardware.

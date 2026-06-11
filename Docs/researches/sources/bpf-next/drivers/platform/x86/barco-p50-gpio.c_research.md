# Research: sources/bpf-next/drivers/platform/x86/barco-p50-gpio.c

Source group: `group-003081-1408909074bb`
Grouped report: `Docs/researches/groups/group-003081-1408909074bb_research.md`

## `sources/bpf-next/drivers/platform/x86/barco-p50-gpio.c`
- Purpose: board-specific platform driver exposing two EC-backed GPIO lines on Barco P50 systems, then wiring them into generic `leds-gpio` and `gpio-keys-polled`.
- Important symbols/config:
  - Low-level EC mailbox protocol is encoded by `P50_CMD_*`, mailbox register offsets, and mailbox GPIO commands.
  - `struct p50_gpio` stores gpiochip state, serialization mutex, I/O base, and child platform devices.
  - Software-node graph (`gpiochip_node`, LED node, key node) synthesizes firmware description for downstream generic drivers.
- Dependencies/integration:
  - Uses DMI gating, raw port I/O (`inb/outb`), gpiochip APIs, software nodes/property entries, and child platform devices.
  - Integrates with generic LED and polled-keyboard drivers instead of implementing bespoke LED/input handling.
- Integration role:
  - Acts as a thin EC-to-gpio bridge so the identify LED/button appear as ordinary GPIO consumers to the rest of the kernel.
- Risks:
  - Mailbox/EC access is timing-sensitive and relies on busy-wait polling with fixed retries.
  - No IRQ-backed button path; polling interval is hardcoded to 100 ms.
  - Access is board-specific and assumes the EC mailbox at fixed I/O base `0x299`.
- Study notes:
  - Most value is in `p50_send_mbox_cmd()` and the software-node setup; the rest is standard gpiochip scaffolding.

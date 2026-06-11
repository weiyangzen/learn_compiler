# Research: sources/bpf-next/arch/sh/boards/mach-rsk/devices-rsk7203.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-rsk/devices-rsk7203.c`
Purpose: device inventory for RSK+7203: SMSC911x Ethernet, GPIO LEDs, and polled GPIO keys. Important symbols: `smsc911x_config`, LED/key tables, and `rsk7203_devices_setup()` which also requests SCIF0 pins, programs `CS1BCR`, and maps IRQ0 to Port B. Dependencies/integration: relies on generic `leds-gpio`, `gpio-keys-polled`, and `smsc911x` drivers. Risks/study: board Ethernet depends on both external bus timing (`CS1BCR`) and pinmux setup, not just platform-device registration.

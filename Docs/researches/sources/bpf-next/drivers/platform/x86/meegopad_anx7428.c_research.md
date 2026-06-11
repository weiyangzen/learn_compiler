# Research: sources/bpf-next/drivers/platform/x86/meegopad_anx7428.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/meegopad_anx7428.c`
- Purpose: Powers on and validates the ANX7428 USB-C/DP controller on specific MeeGoPad boards.
- Important symbols: ACPI GPIO mapping, DMI whitelist, `anx7428_probe()`, register constants `VENDOR_ID`, `DEVICE_ID`, `TX_STATUS`, `OCM_STARTUP`.
- Dependencies/integration: Pure I2C probe driver using ACPI-provided GPIOs and SMBus register access, with a DMI gate and optional `force` override.
- Behavior details: Probe asserts enable/reset lines in a prescribed sequence, polls for the on-chip MCU startup bit, then reads vendor/device IDs for debug confirmation.
- Risks: This is a bring-up-only driver; it does not manage runtime behavior after power-on. DMI gating is narrow, and the warning path suggests unsupported systems can still be forced. Hardcoded delays and power sequencing come from an Android kernel reference.
- Study notes: The ACPI ID says `ANXO7418` while comments state the hardware is really 7428; that mismatch is an explicit platform quirk.

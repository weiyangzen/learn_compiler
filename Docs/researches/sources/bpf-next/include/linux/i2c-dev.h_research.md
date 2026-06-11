# Research: sources/bpf-next/include/linux/i2c-dev.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/i2c-dev.h`
Purpose: kernel-side companion to the userspace `i2c-dev` ABI header. Important symbols: inclusion of `uapi/linux/i2c-dev.h` and `I2C_MAJOR` set to 89. Dependencies/integration: this is a thin definition point for the char-device interface exposed by the i2c-dev driver. Risks/study notes: effectively ABI-facing despite minimal content because major number and UAPI inclusion define the userspace interface anchor.

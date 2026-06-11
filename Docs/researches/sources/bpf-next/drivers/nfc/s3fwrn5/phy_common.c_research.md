# Research: sources/bpf-next/drivers/nfc/s3fwrn5/phy_common.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/s3fwrn5/phy_common.c`
Purpose: Shared GPIO-based power, wake, and mode-transition helpers for S3FWRN5 PHYs.

Important symbols/configuration: `s3fwrn5_phy_set_wake`, `s3fwrn5_phy_power_ctrl`, `s3fwrn5_phy_set_mode`, `s3fwrn5_phy_get_mode`; boot timing constant `S3FWRN5_EN_WAIT_TIME`.

Dependencies/integration: used by both I2C and UART transports; operates on the common GPIO/mutex container from `phy_common.h`.

Risks/study notes: `s3fwrn5_phy_power_ctrl` mutates `mode` before all GPIO sequencing completes; callers assume no failure path from GPIO toggling. Wake asserts incur an unconditional sleep.

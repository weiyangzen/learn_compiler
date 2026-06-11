# Research: sources/bpf-next/drivers/nfc/s3fwrn5/s3fwrn5.h

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/s3fwrn5/s3fwrn5.h`
Purpose: Top-level shared header for Samsung S3FWRN5 core and PHY abstraction.

Important symbols/configuration: mode enum `S3FWRN5_MODE_*`, `s3fwrn5_phy_ops` callback table, `s3fwrn5_info` core state, and inline wrappers `s3fwrn5_set_mode/get_mode/set_wake/write`.

Dependencies/integration: ties together core, firmware, and transport code; core logic never talks directly to I2C/UART, only through `phy_ops`.

Risks/study notes: inline wrappers return `-EOPNOTSUPP` if a PHY callback is absent; callers mostly assume mandatory ops exist.

# Research: sources/bpf-next/drivers/char/ipmi/kcs_bmc.h

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc.h`
- Purpose: base data definitions for KCS BMC devices.
- Important symbols: event bits `KCS_BMC_EVENT_TYPE_OBE`/`IBF`, status bits `KCS_BMC_STR_*`, register layout `struct kcs_ioreg`, and `struct kcs_bmc_device` containing the device handle, channel, register offsets, ops table, and active client.
- Integration role: shared by both transport backends (`aspeed`, `npcm7xx`) and consumers (`cdev_ipmi`, `serio`).
- Study notes: this header is intentionally minimal; operational APIs live in `kcs_bmc_client.h` and `kcs_bmc_device.h`.

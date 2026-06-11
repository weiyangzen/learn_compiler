# Research: sources/bpf-next/drivers/input/mouse/psmouse-smbus.c

Source group: `group-002027-2b4e6041a859`
Grouped report: `Docs/researches/groups/group-002027-2b4e6041a859_research.md`

## `sources/bpf-next/drivers/input/mouse/psmouse-smbus.c`
Purpose: support layer for PS/2 devices that actually report through an SMBus/I2C companion, managing discovery, breadcrumb persistence, detach/reconnect, and cleanup. Important symbols are `struct psmouse_smbus_dev`, the global list/notifier/workqueue, `psmouse_smbus_init()`, adapter scanning/creation helpers, and the disconnect path that may asynchronously unregister the I2C client. Dependencies are `i2c`, `serio`, workqueues, device links, and the `psmouse` core API. Integration role: protocol-specific drivers like Elantech can call this to convert a PS/2-detected device into an SMBus-backed companion while leaving the psmouse side mostly inert (`psmouse_smbus_process_byte()` always completes packets). Risks/study notes: comments call out races with I2C adapter removal, breadcrumb entries may persist when the companion is not yet ready, and the layer intentionally triggers serio rescans when candidate host-notify adapters appear.

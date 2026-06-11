# Research: sources/bpf-next/drivers/mfd/rz-mtu3.c

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/rz-mtu3.c`
- Purpose: Core MFD driver for Renesas RZ/G2L MTU3a timer block, exporting shared register helpers and registering counter/PWM children.
- Important symbols/config:
  - Large `rz_mtu3_*_ch_reg_offs` tables map logical per-channel register indices to physical MMIO offsets.
  - Exported helpers (`rz_mtu3_*_read/write`, `rz_mtu3_enable/disable`, `rz_mtu3_is_enabled`) are the API child drivers use.
  - Shared-register updates are serialized with `spinlock_t lock`; per-channel state gets its own mutex.
  - `rz_mtu3_reset_assert()` tears down children and re-asserts reset via devm action.
- Dependencies/integration:
  - Platform driver; depends on MMIO resource, reset control, and clock.
  - Registers children `rz-mtu3-counter` and `pwm-rz-mtu3` via MFD.
- Risks:
  - Register accessor tables are sparse and channel-specific; callers must pass correct logical offsets for the chosen channel.
  - Several helpers silently return `0` or no-op for unsupported channel/register-width combinations instead of reporting errors.
- Study notes: This file is effectively a hardware access library plus parent probe. The offset tables are the most important data.

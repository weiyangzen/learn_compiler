# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2055.c

Source group: `group-002777-719a6b959a3d`
Grouped report: `Docs/researches/groups/group-002777-719a6b959a3d_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2055.c`
Purpose: static data and helpers for Broadcom 2055 radio programming used with N-PHY hardware: default radio init values and revision-2 channel-switch tables.

Important symbols/configuration: `struct b2055_inittab_entry` stores per-register 5 GHz / 2.4 GHz defaults plus flags; `b2055_inittab[]` is the large initializer, with `UPLOAD` vs `NOUPLOAD` controlling whether normal upload writes the register. `b2055_upload_inittab` walks that table, selects band-specific values, writes registers, and flushes every four writes via `b43_read32(B43_MMIO_MACCTL)`. The `RADIOREGS` and `PHYREGS` macros compress initialization of `b43_nphy_channeltab_rev2[]`, which maps channel number to frequency, an unknown `unk2`, radio programming bytes, and PHY SFO config. `b43_nphy_get_chantabent_rev2` is a linear lookup by channel.

Dependencies: includes `b43.h`, `radio_2055.h`, `phy_common.h`; calls `b43_radio_write16` and `b43_read32`. The channel table type comes from the header and embeds `struct b43_phy_n_sfo_cfg`.

Integration role: provides immutable hardware tuning data used during radio bringup and channel changes. It is effectively firmware-like board-independent configuration compiled into the driver.

Risks: the tables are magic-number heavy and hardware-specific; a single bad entry can break only certain channels/bands and be hard to diagnose. Channel lookup is linear, acceptable for small tables but still a manual data-maintenance point. `unk2` is explicitly undocumented here.

Study notes: separate the file mentally into two assets: default radio register init and channel-switch tuning table. The macros hide field names; cross-reference `radio_2055.h` to see what each byte in `RADIOREGS(...)` means.

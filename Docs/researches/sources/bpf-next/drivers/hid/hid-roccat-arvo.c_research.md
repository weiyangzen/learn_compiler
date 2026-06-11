# Research: sources/bpf-next/drivers/hid/hid-roccat-arvo.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-arvo.c`
Purpose: Roccat Arvo keyboard driver exposing vendor control/report channels through sysfs and a Roccat char device. It manages mode key state, key mask, active profile, button programming blobs, and info blobs.

Important symbols/configuration: sysfs text attrs are `mode_key`, `key_mask`, and `actual_profile`; binary attrs are `button` and `info`; USB transactions go through `roccat_common2_receive()/send()` under `arvo->arvo_lock`; `arvo_init_specials()` ignores the keyboard protocol interface and only binds special handling to the non-keyboard interface, then calls `roccat_connect()`. `arvo_raw_event()` forwards 3-byte special reports to userspace after translating them into `struct arvo_roccat_report`.

Integration role and risks: this driver augments generic HID input with a management/configuration plane and an event side channel for Roccat userspace. Risks are fragile parent walking (`dev->parent->parent`), tight coupling to protocol/interface layout, and direct trust in fixed-size opaque wire structs.

Study notes: this is representative of the older Roccat pattern: per-device sysfs schema, mutexed USB control transfers, and char-device event forwarding.

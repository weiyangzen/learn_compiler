# Research: sources/bpf-next/sound/usb/usx2y/us144mkii.c

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/usb/usx2y/us144mkii.c`
- Purpose: top-level ALSA USB driver for TASCAM US-144/US-144MKII; owns probe/disconnect/PM paths, sound-card creation, and URB/buffer lifetime.
- Important symbols/configuration: module card parameters `index[]`, `id[]`, `enable[]`, global `dev_idx`; `tascam_alloc_urbs()` sizes isoch/bulk/MIDI URBs from endpoint constants; `tascam_suspend()` sends vendor deep-sleep request `VENDOR_REQ_DEEP_SLEEP`; `tascam_resume()` restores altsettings and re-applies `current_rate`.
- Dependencies/integration: depends on `struct tascam_card` and constants from [`us144mkii.h`](sources/bpf-next/sound/usb/usx2y/us144mkii.h); wires in PCM/MIDI/control builders from other `us144mkii_*` units; registers a `usb_driver` with IDs for both US-144 variants.
- Risks/study notes: interface-1 probe path is coupled to interface-0 state via `usb_get_intfdata()`, so multi-interface ordering is subtle; `dev_idx` is global process state, not per-device ID allocator; `tascam_free_urbs()` also frees capture decode/ring buffers, so error unwinding and disconnect rely on strict ownership discipline.

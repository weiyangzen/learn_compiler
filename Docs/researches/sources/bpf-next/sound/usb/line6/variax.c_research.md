# Research: sources/bpf-next/sound/usb/line6/variax.c

Source group: `group-004405-64fbae875ad1`
Grouped report: `Docs/researches/groups/group-004405-64fbae875ad1_research.md`

## `sources/bpf-next/sound/usb/line6/variax.c`
- **Purpose:** Variax Workbench USB driver for control/MIDI startup and device activation; no PCM handling is present here.
- **Important symbols/configuration:** `struct usb_line6_variax` adds a mutable activation buffer and a startup stage. `variax_init_version[]`, `variax_init_done[]`, and `variax_activate[]` are the protocol markers that drive delayed startup. `variax_activate_async()` flips byte `VARIAX_OFFSET_ACTIVATE` before sending a raw message.
- **Dependencies:** Line 6 core startup/message hooks, USB device matching, delayed work, and ALSA card registration.
- **Integration role:** `variax_init()` installs message and disconnect hooks, duplicates the activation message buffer, and kicks off the delayed startup loop; `variax_probe()` binds device IDs to the shared Line 6 probe logic.
- **Risks:** `variax_startup()` registers the card without checking the return value. Startup depends on repeated delayed version requests until the device answers; if the protocol changes or replies never arrive, the loop persists. Message parsing again assumes complete/valid buffer contents.
- **Study notes:** The startup state machine is purely message-driven. Compare it with `pod.c`: both defer `snd_card_register()`, but Variax requires an explicit activate command between version detection and final setup.

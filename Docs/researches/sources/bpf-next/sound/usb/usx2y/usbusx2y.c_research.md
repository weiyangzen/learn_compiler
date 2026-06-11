# Research: sources/bpf-next/sound/usb/usx2y/usbusx2y.c

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/usb/usx2y/usbusx2y.c`
- Purpose: top-level legacy US-X2Y USB ALSA driver; handles card probe/disconnect, module params, interrupt/bulk side channels, and firmware-loader integration.
- Important symbols/configuration: `index[]`, `id[]`, `enable[]`, optional `nrpacks`, `i_usx2y_in04_int()`, `usx2y_async_seq04_init()`, `usx2y_in04_init()`, `snd_usx2y_probe()`, `snd_usx2y_disconnect()`.
- Dependencies/integration: creates `struct usx2ydev`, then `usx2y_hwdep_new()`; later runtime behavior depends on hwdep-triggered audio creation and MIDI helpers from the USB-audio stack.
- Risks/study notes: firmware/control pipe handling is tightly device-specific and comment-documented as historically evolved; pipe-4 output queuing notes possible event loss in a FIXME; much of the setup still uses legacy patterns like global card slots and `sprintf`.

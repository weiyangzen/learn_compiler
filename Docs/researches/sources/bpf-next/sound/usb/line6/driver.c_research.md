# Research: sources/bpf-next/sound/usb/line6/driver.c

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/line6/driver.c`
- Purpose: shared Line 6 device framework for probe/disconnect, control-message transport, async message reception, hwdep buffering, startup work, and suspend/resume.
- Important symbols/configuration: `line6_send_raw_message*()`, `line6_read_data()`, `line6_write_data()`, `line6_start_listen()/stop_listen()`, `line6_probe()`, `line6_disconnect()`, hwdep ops for non-MIDI devices, and `line6_init_cap_control()` for control endpoint setup.
- Dependencies/integration: central owner of `struct usb_line6`; interacts with MIDI, PCM, and device-specific frontends via callbacks (`process_message`, `disconnect`, `startup`, `private_init`).
- Risks/study notes: transport path chooses interrupt vs bulk based on capability bits; several routines use fallback endpoint properties if descriptors are unavailable; async raw-message sending frees only the wrapper, not necessarily caller-owned buffers, so ownership tracing is important.

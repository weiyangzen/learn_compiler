# Research: sources/bpf-next/drivers/accessibility/speakup/spk_ttyio.c

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/spk_ttyio.c`
- Purpose: generic tty line-discipline transport for synths attached as serial/tty devices.
- Important symbols/config: `spk_ttyio_ldisc_ops` (`N_SPEAKUP`), per-device `spk_ldisc_data`, exported `spk_ttyio_ops`, probe/release helpers `spk_ttyio_synth_probe/release`, immediate output helper `spk_ttyio_synth_immediate`, and ldisc registration functions.
- Dependencies: tty core, line-discipline APIs, `speakup_event`, shared synth abstraction and buffering.
- Integration role: reusable transport backend for most external synth drivers, converting tty read/write semantics into the `spk_io_ops` interface.
- Risks: global `speakup_tty` handshake is serialized with a mutex but still relies on a narrow open-time identity check; receive path only buffers one byte when `read_buff_add` is absent, so consumers must keep up; hardware flow control is force-enabled opportunistically and may fail silently.
- Study notes: `get_dev_to_use` prefers `dev_name` over numeric `ser`; Unicode-capable output exists via `synth_out_unicode`, while input uses completion-based handoff from the line discipline.

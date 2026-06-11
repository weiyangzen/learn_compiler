# Research: sources/bpf-next/drivers/accessibility/speakup/speakup_acntpc.c

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/speakup_acntpc.c`
- Purpose: driver for the internal Accent PC synthesizer using direct port probing and `spk_serial_io_ops`.
- Important symbols/config: `synth_acntpc` definition; per-synth vars table (`caps_start/stop`, `rate`, `pitch`, `vol`, `tone`, `direct`); custom `synth_immediate`, `do_catch_up`, `synth_flush`, and `synth_probe`; sysfs attribute group named `acntpc`.
- Dependencies: `serialio.h`, shared var/sysfs helpers, port reservation helpers, `speakup_info.port_tts`, Accent-specific status bits from `speakup_acnt.h`.
- Integration role: plugs one concrete hardware synth into the generic Speakup synth registry via `module_spk_synth`.
- Risks: busy-wait I/O loops, manual probing over a tiny fixed port list, and region stealing behavior if the port is already reserved; `do_catch_up` runs under mixed spinlock/scheduler control and depends on synth fullness polling.
- Study notes: unlike tty-backed synths, this driver manages both port control and timing itself; `module_param_hw_named(port, ...)` allows forcing the base I/O port.

# Research: sources/bpf-next/drivers/accessibility/speakup/spk_types.h

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/spk_types.h`
- Purpose: central Speakup type/enum header. It defines the variable ID/type namespace, per-console reading state, synth driver ABI, and small shared structs like `bleep` and `speakup_info_t`.
- Important symbols: `enum var_id_t` is order-sensitive (`SPELL_DELAY` onward is called out as externally depended on); `struct spk_synth` is the main synth driver contract; `struct spk_io_ops` abstracts serial/device I/O; `module_spk_synth()` wraps synth module registration.
- Dependencies/integration: tied to Linux VT/TTY, sysfs, device model, locking, and low-level I/O headers. The macros like `spk_x`, `spk_pos`, `spk_shut_up` assume a global `speakup_console[]` indexed by `vc->vc_num`.
- Risks/study notes: enum ordering is ABI-like inside Speakup; the console-state access macros hide global shared state and make call-site locking assumptions easy to miss. `struct spk_synth` is the main object to study before reading synth implementations.

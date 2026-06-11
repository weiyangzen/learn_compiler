# Research: sources/bpf-next/drivers/accessibility/speakup/spk_priv.h

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/spk_priv.h`
- Purpose: semi-private shared header for core/synth implementation details.
- Important symbols/config: defaulting macros (`SYNTH_START`, `SYNTH_CHECK`), transport/probe prototypes, shared speech-buffer APIs, `synth_printf`, synth registry helpers, and exported globals `speakup_info`, `synth_time_vars`, `spk_serial_io_ops`, `spk_ttyio_ops`.
- Dependencies: `spk_types.h`, `spk_priv_keyinfo.h`.
- Integration role: implementation-facing contract used by the core engine and synth drivers; complements the more public `speakup.h`.
- Risks: broad surface area encourages tight coupling; many drivers depend directly on global mutable state and transport backends through this header.
- Study notes: `SYNTH_CHECK` is used as a simple check value in synth descriptors, not as a versioned ABI.

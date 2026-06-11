# Research: sources/bpf-next/sound/pci/emu10k1/irq.c

Source group: `group-004246-b5c4c083fe7d`
Grouped report: `Docs/researches/groups/group-004246-b5c4c083fe7d_research.md`

## `sources/bpf-next/sound/pci/emu10k1/irq.c`

- Purpose: top-level interrupt dispatcher for EMU10K1-family devices.
- Important symbols:
  - `snd_emu10k1_interrupt()` loops on `IPR`, decodes pending bits, invokes registered subsystem callbacks, disables orphaned interrupt sources, and ACKs `orig_status`.
  - Handles voice loop/half-loop IRQs by reading `CLIP*`/`HLIP*`, dispatching per-voice handlers, and ACKing or disabling voices.
  - Also routes ADC/MIC/EFX capture, MIDI/MIDI2, timer, S/PDIF status, DSP, P16V, and GPIO interrupts.
- Dependencies/configuration:
  - Depends on callback pointers populated elsewhere (`capture_interrupt`, `midi.interrupt`, `p16v_interrupt`, etc.).
  - Uses `snd_emu10k1_ptr_read()` for voice interrupt pending masks.
- Integration role:
  - Central fan-out point connecting hardware IRQ status to PCM/timer/MIDI/DSP subsystems.
- Risks:
  - 1000-iteration timeout guards against IRQ storms or stuck status bits.
  - Unhandled status bits are logged but still ACKed wholesale; debugging unexpected hardware states depends on these logs.
- Study notes: cross-reference with `emupcm.c`, `timer.c`, and `p16v.c` to see where callback pointers are installed and what each interrupt path expects.

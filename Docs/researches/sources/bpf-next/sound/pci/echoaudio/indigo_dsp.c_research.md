# Research: sources/bpf-next/sound/pci/echoaudio/indigo_dsp.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/indigo_dsp.c`
- Indigo-specific DSP hooks for a no-ASIC, internal-clock-only, vmixer-enabled card.
- Important symbols: `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()` no-op, `set_sample_rate()`, `set_vmixer_gain()`, `update_vmixer_level()`.
- Dependencies: MIA-style control-register constants (`MIA_*`), generic handshake/vector helpers, and vmixer fields in `struct comm_page`.
- Integration role: minimal board policy for sample-rate selection and software-controlled output routing.
- Risks: `set_sample_rate()` only updates hardware when the control register changes; callers expecting comm-page `sample_rate` updates on repeated writes will not get them. No explicit rate validation beyond a fixed switch.
- Study notes: the vmixer implementation pattern here is reused nearly verbatim in several Indigo/Mia variants.

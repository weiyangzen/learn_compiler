# Research: sources/bpf-next/sound/pci/au88x0/au88x0_xtalk.c

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/au88x0/au88x0_xtalk.c`
Purpose: Programs the XTALK cross-talk cancellation hardware and stores all known coefficient/delay/gain presets.

Important symbols/configuration: large constant tables for “wide,” “narrow,” “diamond,” pipe, and zero modes; low-level `vortex_XtalkHw_Set*` writers for EQ/XT coefficients, states, gains, delay, delay lines, sample rate, and control; higher-level `ProgramPipe/ProgramXtalkWide/ProgramXtalkNarrow/ProgramDiamondXtalk`.

Dependencies: `au88x0_xtalk.h`, MMIO helpers, and `vortex_t`.

Integration role: sits after A3D slices in the A3D playback path. `Vort3DRend_Initialize()` in `au88x0_a3d.c` selects one XTALK preset and enables the block.

Risks: almost entirely reverse-engineered constants. Right-channel XT programming frequently reuses left-channel constants. Many getters are disabled. Mode correctness depends on opaque presets rather than computed transforms.

Study notes: `vortex_XtalkHw_ZeroState()` is a good map of the whole hardware state vector. XTALK control appears centered on register `0x24660`, which packs enable, sample rate, and delay fields.

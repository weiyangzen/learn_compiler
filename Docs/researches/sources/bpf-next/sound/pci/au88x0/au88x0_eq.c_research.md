# Research: sources/bpf-next/sound/pci/au88x0/au88x0_eq.c

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/au88x0/au88x0_eq.c`
Purpose: Hardware EQ programming and ALSA control surface for AU8810/AU8830 equalizer and A3D bypass gain.

Important symbols/configuration: low-level `vortex_EqHw_*` MMIO writers program coefficients, gains, states, bypass gains, levels, sample rate, and control; higher-level `vortex_Eqlzr_*` manages cached state, bypass mode, and band updates; ALSA controls expose enable, per-band gain, and peaks.

Dependencies: uses `au88x0_eq.h` types, includes `au88x0_eqdata.c` for coefficient/gain tables, depends on ALSA controls and core init/shutdown paths.

Integration role: inserted into the codec playback path in `vortex_connect_codecplay()` for non-AU8820 chips; also receives A3D bypass gain programming to mix A3D output around/through EQ.

Risks: many register meanings are still inferred. `asEqCoefsPipes` has 64 elements while most coefficient writers consume 50, implying extra unused tail data. `vortex_eq_free()` does not unregister individual controls, only shuts down hardware. The bypass logic uses opaque fields (`this54`, `this28`) with comments guessing semantics.

Study notes: `vortex_Eqlzr_init()` shows full programmed sequence: zero state, set sample rate `0x11`, load “normal” coefficients, enable bypass/gains, then enable hardware. `sign_invert()` exists because the hardware saturates on `-32768`.

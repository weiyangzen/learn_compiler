# Research: sources/bpf-next/sound/pci/au88x0/au88x0_a3d.c

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/au88x0/au88x0_a3d.c`
Purpose: MMIO-side implementation of Aureal A3D source programming, cross-talk hookup, and ALSA controls for per-source 3D parameters.

Important symbols/configuration: `a3dsrc_*` helpers write HRTF, ITD, gain, atmospheric filter, delay-line, and slice control registers via `a3d_addrA/B`; `vortex_Vort3D_enable/disable/connect()` integrate A3D with XTALK and mixer routing; `snd_vortex_a3d_*` defines ALSA controls. `au88x0_a3ddata.c` is textually included for defaults like `A3dHrirImpulse` and tracking constants.

Dependencies: relies on `vortex_t`, `hwwrite/hwread`, routing/resource helpers from `au88x0_core.c`, XTALK programming from `au88x0_xtalk.*`, and ALSA control APIs from the shared driver headers.

Integration role: sits between PCM A3D playback allocation in `au88x0_core.c`/`au88x0_pcm.c` and the actual A3D hardware blocks. A3D streams route SRC output into A3D, then into XTALK, then mixer outputs.

Risks: several translation routines are unimplemented (`vortex_a3d_coord2*`, `vortex_a3d_translate_filter`), so ALSA controls do not compute meaningful spatial parameters. `snd_vortex_a3d_itd_put()` calls `vortex_a3d_coord2itd()` with `a->hrtf[...]` instead of `a->itd`, suggesting a type/logic bug. `snd_vortex_a3d_filter_info()` advertises `count = 4` but `filter_put()` reads 6 values. `snd_vortex_a3d_get()` is a stub; unregister is empty. Many getters are `#if 0`, confirming write-only, incomplete support.

Study notes: `a3dsrc_ProgramPipe()` is the clearest “known-good” path: zero time constants, unity gains, zero ITD, impulse HRTFs. `a3dsrc_ZeroStateA3D()` only zeroes slice I/O, not every source state, because `a3dsrc_ZeroState(a)` is commented out.

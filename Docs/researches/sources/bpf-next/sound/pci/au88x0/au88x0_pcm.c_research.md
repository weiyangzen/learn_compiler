# Research: sources/bpf-next/sound/pci/au88x0/au88x0_pcm.c

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/au88x0/au88x0_pcm.c`
Purpose: ALSA PCM frontend for AU88x0 ADB/SPDIF/A3D/WT/I2S streams, including runtime constraints, DMA setup, trigger control, position reporting, SPDIF controls, and per-subdevice PCM volume controls.

Important symbols/configuration: per-device `snd_pcm_hardware` structs, `VORTEX_PCM_TYPE()` hack storing type in `pcm->name[40]`, standard ALSA callbacks `snd_vortex_pcm_*`, SPDIF kcontrols, and `snd_vortex_new_pcm()`.

Dependencies: heavy dependence on `au88x0_core.c` for route allocation, DMA setup, format conversion, SRC programming, FIFO control, and mixer volume application.

Integration role: user-facing PCM layer. It allocates hardware routes in `hw_params`, configures DMA in `prepare`, starts/stops FIFOs in `trigger`, and maps user controls to mixer gain state.

Risks: `VORTEX_PCM_TYPE()` abusing a character in `pcm->name` is brittle. WT support is explicitly described as non-working. Playback and capture share the same ops struct, relying on lower layers and runtime state rather than distinct handlers. SPDIF rate control only reprograms hardware; stream conflicts are handled elsewhere.

Study notes: the most important control flow is `hw_params -> vortex_adb_allocroute() -> prepare -> vortex_adbdma_setmode()/vortex_adb_setsrc() -> trigger`. PCM playback volume works by remembering which mixin resources were allocated per subdevice.

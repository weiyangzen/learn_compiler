# Research: sources/bpf-next/sound/pci/maestro3.c

Source group: `group-004252-5e210d130ed3`
Grouped report: `Docs/researches/groups/group-004252-5e210d130ed3_research.md`

## `sources/bpf-next/sound/pci/maestro3.c`
- Purpose: monolithic ALSA PCI driver for ESS Maestro3/Allegro/Canyon3D-2, covering PCI probe, DSP/ASSP firmware loading, AC97 codec control, PCM playback/capture, hardware-volume handling, GPIO amp control, and suspend/resume.
- Important symbols/configuration: module params `index[]`, `id[]`, `enable[]`, `external_amp[]`, `amp_gpio[]`; hardware state in `struct snd_m3`; per-stream state in `struct m3_dma`; large register/memory map macros for PCI config, host registers, ASSP code/data memory, kernel data (`KDATA_*`) and client data (`CDATA_*`).
- Dependencies: ALSA core/PCM/AC97/control/info, PCI and DMA APIs, firmware loader (`ess/maestro3_assp_kernel.fw`, `ess/maestro3_assp_minisrc.fw`), optional input layer for hardware volume keys, low-level port I/O.
- Integration role: `snd_m3_create()` wires device enablement, firmware fetch, BAR ownership, DSP init, mixer creation, PCM creation, IRQ registration, and PM state; `module_pci_driver(m3_driver)` exposes the driver to PCI core.
- Runtime model: PCM prepare programs DSP client memory (`snd_m3_pcm_setup1/2`, `snd_m3_playback_setup`, `snd_m3_capture_setup`); trigger toggles DSP readiness/timer usage; interrupt path consumes ASSP timer notifications and advances ALSA periods via `snd_m3_update_ptr()`.
- Hardware-specific behavior: extensive PCI quirk tables for amp GPIO, IrDA GPIO avoidance, hardware-volume debounce, and HP OmniBook GPIO handling; AC97 reset and external amp control are board-sensitive.
- Risks: DSP list packing (`snd_m3_add_list`) never checks `list->max`; `hw_params` silently truncates misaligned DMA addresses instead of rejecting; most ASSP memory handling is hard-coded to Rev B layouts/offsets; capture/playback correctness depends on proprietary firmware contracts encoded only as magic offsets/constants.
- Study notes: follow the lifecycle `probe -> snd_m3_create -> snd_m3_chip_init -> snd_m3_assp_init -> snd_m3_mixer -> snd_m3_pcm`; for debugging audio flow, the critical shared state is `s->inst.data` plus `KDATA_*` timer/list slots.

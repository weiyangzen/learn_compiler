# Research: sources/bpf-next/sound/ppc/awacs.c

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/ppc/awacs.c`
- Purpose: low-level control and mixer implementation for AWACS/Screamer-based PowerMac audio hardware, including optional external amp handling and automute.
- Important symbols: `snd_pmac_awacs_write[_reg]()` perform codec command writes; `screamer_recalibrate()` handles resume recalibration; `AWACS_VOLUME`/`AWACS_SWITCH` macros generate mixer controls; `snd_pmac_awacs_init()` picks machine-specific mixer layouts and callbacks.
- Dependencies: `pmac.h`/`awacs.h`, Open Firmware machine checks, optional CUDA/ADB support for external amp control, ALSA control APIs.
- Integration role: selected by `powermac.c` for `PMAC_AWACS`/`PMAC_SCREAMER`; fills `chip->set_format`, suspend/resume hooks, mixer controls, and automute handlers.
- Risks: mixer selection is heavily model-specific via `of_machine_is_compatible()`. External amp path uses polling CUDA requests. `snd_pmac_awacs_put_volume()` returns `oldval != reg`, which looks suspicious because change detection should likely compare `oldval` and `val`.
- Study notes: `chip->awacs_reg[]` is the authoritative register cache. Automute behavior differs for iMac generations and external-amp systems, so headphone-detection semantics are model-dependent.

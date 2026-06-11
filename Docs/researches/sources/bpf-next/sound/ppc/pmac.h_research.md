# Research: sources/bpf-next/sound/ppc/pmac.h

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/ppc/pmac.h`
- Purpose: shared private header for PowerMac audio drivers.
- Important symbols: `struct pmac_dbdma`, `struct pmac_stream`, `enum snd_pmac_model`, `struct snd_pmac`, and `struct pmac_keywest`; exported prototypes for common init/PCM/beep/power functions.
- Dependencies: ALSA control/PCM headers, AWACS register definitions, ADB/CUDA/PMU, DBDMA, OF, and PMac platform support.
- Integration role: the common state container tying together frontend probe code, shared DMA core, chip-specific mixer backends, and optional I2C codec transport.
- Risks: `struct snd_pmac` is large and callback-heavy; many fields are meaningful only for some models, so lifecycle/order assumptions matter.
- Study notes: `playback` and `capture` each maintain allowed format/frequency masks to approximate half/full duplex capability constraints. `PMAC_SUPPORT_AUTOMUTE` is enabled unconditionally in this header for this build.

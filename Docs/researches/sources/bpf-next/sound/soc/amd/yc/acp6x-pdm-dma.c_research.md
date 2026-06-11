# Research: sources/bpf-next/sound/soc/amd/yc/acp6x-pdm-dma.c

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/amd/yc/acp6x-pdm-dma.c`
Purpose: ALSA SoC component/DAI for Yellow Carp PDM capture over the ACP WOV block. Important symbols are the fixed capture hardware profile (`48 kHz`, `S32_LE`, stereo), `pdm_gain` module parameter, DMA/PTE programming in `acp6x_config_dma()`, WOV start/stop helpers, and PM resume/suspend hooks; it depends on `acp6x.h` register definitions plus ALSA/PM runtime, and is the CPU/platform endpoint used by the machine driver. Risks/study notes: capture-only and format/rate-fixed design is intentional but rigid; several helper `direction` parameters are unused; and `acp6x_pdm_dma_open()` allocates `runtime->private_data` but `close()` never frees it, which looks like a leak path worth checking.

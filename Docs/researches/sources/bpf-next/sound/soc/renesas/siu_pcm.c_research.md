# Research: sources/bpf-next/sound/soc/renesas/siu_pcm.c

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/renesas/siu_pcm.c`
- Purpose: SIU PCM/DMA engine driver handling ALSA open/close/prepare/trigger/pointer and period-by-period DMA submission through workqueues.
- Important symbols: `siu_ports[]` global port table; `siu_io_work()` submits next DMA transfer for current period; `siu_dma_tx_complete()` advances `cur_period`, reschedules work, and notifies ALSA with `snd_pcm_period_elapsed()`.
- Dependencies/integration: Uses SuperH DMA engine filtering with `struct sh_dmae_slave`, SIU register bits from `siu.h`, and exports `siu_component` consumed by `siu_dai.c`.
- Buffer model: Only period-granularity progress is tracked; `siu_pcm_pointer_dma()` reports position from `cur_period`, not in-period residue.
- Integration role: `siu_pcm_new()` allocates the single usable SIU port per platform device, initializes work items, and managed DMA buffers; DAI-side prepare/start logic relies on the `rw_flg` state maintained here.
- Risks/study notes: DMA descriptors are recreated every period from worker context; `rw_flg` is a simple flag without explicit locking; `siu_pcm_stmread_start()` rejects very large `xfer_cnt`, suggesting hardware/descriptor width assumptions.

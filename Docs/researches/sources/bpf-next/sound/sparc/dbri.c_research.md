# Research: sources/bpf-next/sound/sparc/dbri.c

Source group: `group-004402-36212453e28e`
Grouped report: `Docs/researches/groups/group-004402-36212453e28e_research.md`

## `sources/bpf-next/sound/sparc/dbri.c`
- Purpose/integration: full ALSA driver for the SPARC DBRI + CS4215 codec pair; it manages DBRI command/interrupt rings, timeslot pipes, DMA descriptor rings, CS4215 control/data mode switching, PCM playback/capture, mixer controls, proc inspection, and OF platform registration.
- Important symbols/deps: `struct snd_dbri` owns MMIO/DMA memory, pipe tables, command queue state, codec state, and per-stream info; the core execution model is `dbri_cmdlock()/dbri_cmdsend()/dbri_cmdwait()`, pipe setup (`setup_pipe`, `link_time_slot`, `setup_descs`), codec programming (`cs4215_*`), and interrupt dispatch (`dbri_process_interrupt_buffer`); depends on SBUS MMIO, coherent DMA, ALSA PCM/control/proc, and OF/platform APIs.
- Risks/study notes: this file is hardware-sequencing heavy and timing-sensitive, especially CHI master/slave transitions and fixed-pipe control writes; visible bugs/risky spots include DMA unmap size using `runtime->buffer_size` frames instead of byte count in `snd_dbri_hw_free()`, and `snd_cs4215_put_single()` computing `changed` after overwriting the register shadow; follow startup in order `dbri_initialize()` -> `cs4215_init()` -> `cs4215_setctrl()/cs4215_open()` -> `snd_dbri_prepare()/xmit_descs()`.

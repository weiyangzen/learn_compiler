# Research: sources/bpf-next/include/video/metronomefb.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/metronomefb.h`
Purpose: shared command, state, and board-ops definitions for the Metronome framebuffer driver. Important symbols are `struct metromem_cmd` (64-byte command packet with checksum), `struct metronomefb_par` (DMA-backed command/waveform/image/checksum buffers plus waitqueue/runtime state), and `struct metronome_board` (reset/standby/IRQ/setup/panel hooks and geometry data). Dependencies are framebuffer, module, DMA, and waitqueue types; integration is a generic controller core layered over board-specific I/O and a host LCD controller; risks are implicit checksum/buffer sizing rules and complicated lifetime coupling through `host_fbinfo`. Study note: `met_wait_event`/`met_wait_event_intr` and `setup_irq` likely define the real execution model.

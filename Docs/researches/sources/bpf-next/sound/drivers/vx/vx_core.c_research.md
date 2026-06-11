# Research: sources/bpf-next/sound/drivers/vx/vx_core.c

Source group: `group-004214-4c7f90a8a739`
Grouped report: `Docs/researches/groups/group-004214-4c7f90a8a739_research.md`

## `sources/bpf-next/sound/drivers/vx/vx_core.c`
- Purpose: VX hardware/DSP core: register polling, command transport, boot/image loading, IRQ handling, suspend/resume, proc status, and core object construction.
- Important symbols: `snd_vx_check_reg_bit()`, `vx_send_msg_nolock()` / `vx_send_msg()`, `vx_send_rih_nolock()`, `snd_vx_load_boot_image()`, `snd_vx_dsp_load()`, `snd_vx_irq_handler()`, `snd_vx_threaded_irq_handler()`, `snd_vx_create()`.
- Dependencies/integration: uses `vx_cmd` RMH setup, hardware ops callbacks (`reset_board`, `load_dsp`, register I/O, clock/control ops), IRQ event decoding via `CMD_TEST_IT`, and delegates PCM updates to `vx_pcm_update_intr()`.
- Risks/study notes: command transport is strict state-machine code around TX/RX/CHK bits and propagates VX-specific negative error codes; `snd_vx_check_reg_bit()` busy-spins with timeout and no sleep; stale-chip checks guard many paths to stop further DSP interaction after fatal failures.

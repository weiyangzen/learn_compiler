# Research: sources/bpf-next/sound/pci/pcxhr/pcxhr_core.c

Source group: `group-004255-d0b249dc6758`
Grouped report: `Docs/researches/groups/group-004255-d0b249dc6758_research.md`

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_core.c`
- Purpose: low-level DSP/PLX transport layer implementing register access, firmware transfer primitives, RMH message protocol, pipe start/stop sequencing, and IRQ/threaded-IRQ handling.
- Important symbols:
  - Register maps/macros: `PCXHR_PLX_*`, `PCXHR_DSP_*`, `PCXHR_INPB/OUTPB/INPL/OUTPL`.
  - Transport helpers: `pcxhr_check_reg_bit()`, `pcxhr_send_it_dsp()`, `pcxhr_download_dsp()`.
  - Firmware-stage helpers: `pcxhr_reset_xilinx_com`, `pcxhr_reset_dsp`, `pcxhr_load_*_binary`.
  - RMH machinery: `pcxhr_cmd_info`, `pcxhr_dsp_cmds[]`, `pcxhr_init_rmh()`, `pcxhr_send_msg()`, `pcxhr_set_pipe_cmd_params()`.
  - Pipe/IRQ runtime: `pcxhr_set_pipe_state()`, `pcxhr_write_io_num_reg_cont()`, `pcxhr_interrupt()`, `pcxhr_threaded_irq()`, `pcxhr_update_timer_pos()`.
- Dependencies/integration:
  - Hardware-facing implementation consumed by probe, firmware loader, PCM start/stop, mixer updates, and procfs diagnostics.
  - Uses `pcxhr_mgr->prmh` as shared scratch storage for threaded IRQ async-event processing.
- Risks:
  - Timing-sensitive polling/handshake loops (`pcxhr_check_reg_bit`, pipe start retries, DSP boot delays) are hardware-specific and failure-prone on marginal devices.
  - `pcxhr_send_msg_nolock()` mixes control-path and IRQ-related hardware state; misuse outside `msg_lock`-protected contexts would corrupt RMH transactions.
  - `pcxhr_update_timer_pos()` unlocks and re-locks `mgr->lock` around `snd_pcm_period_elapsed()`, so callers must tolerate state changes across the callback.
  - `pcxhr_read_rmh_status()` truncates long statuses to the caller buffer size after reading; consumers must not assume full async payload retention.
- Study notes:
  - The driver speaks a mailbox/RMH DSP protocol, not MMIO ring descriptors.
  - Pipe start is two-phase: precheck with `CMD_CAN_START_PIPE`, toggle via `CMD_CONF_PIPE`, then explicit synchronous verification via `MBOX2`.
  - Interrupt top half only acknowledges and snapshots cause bits; heavy work, timer-position updates, and async message reads happen in the threaded handler.

# Research: sources/bpf-next/sound/pci/pcxhr/pcxhr_hwdep.c

Source group: `group-004255-d0b249dc6758`
Grouped report: `Docs/researches/groups/group-004255-d0b249dc6758_research.md`

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_hwdep.c`
- Purpose: firmware-loading and post-firmware hardware bring-up path, including DSP capability checks, board reset, pipe allocation, PCM/mixer creation, and firmware-file sequencing.
- Important symbols:
  - `pcxhr_init_board()`: enables DSP IRQs, validates `CMD_SUPPORTED` capabilities, requests DSP version, then dispatches to generic or HR22 sub-init.
  - `pcxhr_sub_init()`: generic-board post-firmware setup, detecting analog daughterboard and unmuting I/O.
  - `pcxhr_reset_board()`: orderly mute/reset path keyed off which firmware stages were loaded.
  - Pipe management: `pcxhr_dsp_allocate_pipe()`, `pcxhr_config_pipes()`, `pcxhr_start_pipes()`.
  - Firmware orchestration: `pcxhr_dsp_load()` and `pcxhr_setup_firmware()` with `fw_files` matrix and `MODULE_FIRMWARE()` declarations.
- Dependencies/integration:
  - Uses `pcxhr_core` for actual transfer and RMH messaging.
  - Calls into `pcxhr_mix22` or generic init depending on `mgr->is_hr_stereo`.
  - Creates PCM devices and mixers only after the final DSP image is running.
- Risks:
  - Firmware sequencing is strict and positional: indexes `0..4` are semantic stages, not just filenames.
  - `pcxhr_reset_board()` partially rewrites `mgr->dsp_loaded` when resetting Xilinx communication; readers must understand that this is stateful teardown, not just cleanup.
  - Pipe allocation assumes board layout `i*2(+j)` for first audio indices; changes to chip topology would require coordinated protocol updates.
- Study notes:
  - Despite the file name, this is effectively the board bootloader/orchestrator, not a userspace hwdep interface implementation.
  - The firmware sets distinguish multiple hardware families mostly by Xilinx and boot/main DSP image selection.

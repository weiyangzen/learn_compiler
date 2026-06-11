# Research: sources/bpf-next/sound/drivers/vx/vx_uer.c

Source group: `group-004214-4c7f90a8a739`
Grouped report: `Docs/researches/groups/group-004214-4c7f90a8a739_research.md`

## `sources/bpf-next/sound/drivers/vx/vx_uer.c`
- Purpose: IEC958/UER handling and clock management for VX cards, including internal clock programming, external sync detection, board/DSP resync commands, and channel-status bit I/O.
- Important symbols: `vx_modify_board_clock()`, `vx_modify_board_inputs()`, `vx_read_one_cbit()`, `vx_write_one_cbit()`, `vx_read_uer_status()`, `vx_calc_clock_from_freq()`, `vx_set_internal_clock()`, `vx_set_iec958_status()`, `vx_set_clock()`, `vx_change_frequency()`.
- Dependencies/integration: uses DSP commands from `vx_cmd.h`, codec mute helpers from `vx_mixer.c`, and hardware register access methods chosen by PCMCIA vs non-PCMCIA device type.
- Risks/study notes: IEC958 status writes are done bit-by-bit in a loop; `vx_set_clock()` may switch clock source based on auto/external mode and current audio source, so source-sync behavior is distributed across mixer and UER state rather than localized.

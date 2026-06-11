# Research: sources/bpf-next/drivers/comedi/drivers/dmm32at.c

Source group: `group-001204-03d213c133fd`
Grouped report: `Docs/researches/groups/group-001204-03d213c133fd_research.md`

## `sources/bpf-next/drivers/comedi/drivers/dmm32at.c`
- Purpose and integration: Diamond-MM-32-AT driver with AI insn/command support, AO writes, and a paged 8255 digital subdevice.
- Important symbols/configuration: board paging via `DMM32AT_CTRL_PAGE_*` is used to switch between core regs, 8254 regs, 8255 regs, and calibration space; AI setup uses `dmm32at_rangebits[]`, programmable low/high scan channels, FIFO reset/scan-enable control, and timer programming in `dmm32at_setaitimer()`.
- Risks and study notes: reset-time probing only succeeds when the board is jumpered for single-ended AI, as the comment notes; async AI only supports internal timer pacing; AO range tables expose all possibilities even though actual DAC ranges are jumper-selected.

# Research: sources/bpf-next/drivers/comedi/drivers/das16.c

Source group: `group-001204-03d213c133fd`
Grouped report: `Docs/researches/groups/group-001204-03d213c133fd_research.md`

## `sources/bpf-next/drivers/comedi/drivers/das16.c`
- Purpose and integration: large ISA DAS16-family driver covering many Keithley/ComputerBoards models with insn I/O plus DMA-backed AI commands.
- Important symbols/configuration: big board table captures maxdata, speed, gain family, AO/8255 presence, I/O span, and ID nibble; async AI path combines 8254 pacing, ISA DMA, and a software timer (`das16_timer_interrupt()`) that polls DMA progress; attach logic also supports user-defined AI/AO ranges when boards lack programmable gain.
- Risks and study notes: command validation requires consecutive channels with identical gain; DMA only uses ISA channels 1 or 3; `option[1]` IRQ is effectively obsolete here, while odd 16-byte base placements can disable the 8255 subdevice.

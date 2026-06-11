# Research: sources/bpf-next/drivers/comedi/drivers/me_daq.c

Source group: `group-001205-6c7c55629332`
Grouped report: `Docs/researches/groups/group-001205-6c7c55629332_research.md`

## `sources/bpf-next/drivers/comedi/drivers/me_daq.c`
PCI Comedi driver for ME-2000i/2600i boards, with optional firmware load for ME-2600i and support for AI, AO, and DIO via BAR2 MMIO plus PLX9052 control. Important symbols are the two control-register mirrors in `me_private_data`, the AI chanlist FIFO encoding, DAC mode control bits, and the Xilinx download/reset sequence in `me2600_xilinx_download()`. Integration is simpler than `me4000`: only insn-style AI/AO/DIO, no command streaming; risks are firmware dependency for one board family, no interrupt-driven acquisition despite many IRQ bits, a local helper named `sleep()` wrapping `schedule_timeout_interruptible()`, and attach assumes BAR0/BAR2 remaps succeed without fallback paths.

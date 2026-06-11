# Research: sources/bpf-next/drivers/comedi/drivers/ni_65xx.c

Source group: `group-001206-9454b852226c`
Grouped report: `Docs/researches/groups/group-001206-9454b852226c_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_65xx.c`
Purpose: Generalized Comedi driver for many NI 65xx static DIO boards, covering pure DI, pure DO, mixed DIO, filtering, and limited interrupt support. It abstracts board variation through `struct ni_65xx_board` counts for DIO/DI/DO ports plus a `legacy_invert` quirk flag.

Important symbols/configuration: `NI_65XX_*` macros define the main and per-port register layout; `ni_65xx_dio_insn_config()` handles filter setup plus runtime direction control for `COMEDI_SUBD_DIO`; `ni_65xx_dio_insn_bits()` performs per-port read/modify/write and uses `s->io_bits` to emulate legacy inverted outputs. `ni_65xx_legacy_invert_outputs` is a module parameter that restores old behavior on selected boards. `ni_65xx_mite_init()` programs BAR0 MITE windowing so BAR1 MMIO is accessible.

Dependencies/integration: Uses Comedi PCI helpers, Linux IRQ support, and Comedi instruction/command APIs. Attach creates four subdevices: DI, DO, DIO, and an always-present interrupt DI subdevice that gains `SDF_CMD_READ` only if IRQ setup succeeded.

Risks/study notes: The file header explicitly says interrupt subdevice 3 is probably broken except maybe on 6514, so command-mode interrupt functionality should be treated cautiously. Filtering is global-interval/per-channel-enable hardware; setting one channel’s interval overwrites the board-wide filter period for all filtered channels. DIO configuration stores base port number in `s->private` via integer-to-pointer casts, which is common in old kernel code but easy to misread.

# Research: sources/bpf-next/drivers/comedi/drivers/ni_mio_common.c

Source group: `group-001207-e51b8cc7ab2d`
Grouped report: `Docs/researches/groups/group-001207-e51b8cc7ab2d_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_mio_common.c`
- Shared core for NI DAQ-STC/M-series Comedi drivers; explicitly intended to be `#include`d by board-bus wrappers. It centralizes subdevice setup, register access, AI/AO/DIO command engines, DMA, routing, calibration, EEPROM, serial, RTSI/PFI, GPCT, and IRQ handling.
- Important symbols/config:
  `ni_gainlkup` and `ni_range_lkup` translate board gain tables into hardware gain codes and Comedi ranges.
  `ni_writel/ni_writew/...` and `ni_stc_readw/ni_stc_writew/...` abstract MMIO vs port-I/O and E-series windowed STC vs M-series direct register maps.
  `m_series_stc_{read,write}_regmap` is the key M-series compatibility layer.
  `ni_set_bitfield()` maintains soft copies of shared registers such as interrupt enables and DMA selectors.
- AI path: `ni_ai_reset()`, `ni_ai_cmdtest()`, `ni_ai_cmd()`, `ni_ai_insn_read()`, `ni_ai_munge()`, FIFO drain helpers, and `shutdown_ai_command()` implement both single-shot and streaming capture. There are many board-specific branches for 611x, 6143, 622x/625x/628x, and DMA vs non-DMA behavior.
- AO path: `ni_ao_reset()`, `ni_ao_cmdtest()`, `ni_ao_cmd()`, `ni_ao_arm()`, `ni_ao_insn_write()`, plus M-series vs older AO channel/range configuration. Command setup is split into small DAQ-STC-oriented helpers for trigger, counters, update source, channel order, stop conditions, FIFO mode, and interrupts.
- DMA/integration: under `PCIDMA`, MITE channel request/release/setup exists for AI, AO, GPCT, and correlated DIO. `ni_E_init()` allocates/initializes all subdevices and wires command callbacks; `ni_E_interrupt()` fans out interrupt status to AI/AO/GPCT/CDIO handlers.
- Dependencies visible here: Comedi core buffer/cmd APIs, `comedi_8255`, MITE DMA support, NI routing helpers (`ni_assign_device_routes`, `ni_route_to_register`, etc.), NI counter/timer helpers (`ni_tio_*`), and many `ni_stc.h` register/macros supplied by includers.
- Risks/study notes:
  locking is intricate (`window_lock`, `soft_reg_copy_lock`, `mite_channel_lock`, `dev->spinlock`) and easy to break;
  many comments note uncertain or board-specific behavior;
  611x/6143 FIFO ordering and “stranded sample” handling are fragile;
  routing code uses reference-counted intermediate muxes (`RGOUT0`, `RTSI_BRD`) and special contracts from `ni_routes.c`.
  Best reading order: `ni_E_init()` -> subdevice callbacks -> `ni_E_interrupt()` -> routing helpers.

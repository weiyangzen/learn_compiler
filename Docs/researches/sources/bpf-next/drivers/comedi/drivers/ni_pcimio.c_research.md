# Research: sources/bpf-next/drivers/comedi/drivers/ni_pcimio.c

Source group: `group-001207-e51b8cc7ab2d`
Grouped report: `Docs/researches/groups/group-001207-e51b8cc7ab2d_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_pcimio.c`
- PCI/PCIe/PXI/PXIe wrapper for the shared NI MIO core. It contributes the very large board capability table, enables `PCIDMA`, does MITE setup, and adds a few PCI/M-series-specific helpers before deferring to `ni_mio_common.c`.
- Important symbols/config:
  `ni_boards[]` is the main hardware manifest: device name, channel/fifo/speed/range metadata, register-family tags (`reg_type`), DIO width, alt routing aliases, and calibration model.
  Local range tables such as `range_ni_E_ao_ext`, `range_ni_M_628x_ao`, and `range_ni_M_625x_ao` cover AO ranges not shared with the common file.
  `pcimio_{ai,ao,gpct0,gpct1,dio}_change()` connect Comedi buffer changes to MITE rings.
- PCI-specific helpers:
  `m_series_init_eeprom_buffer()` temporarily remaps a MITE window to read M-series EEPROM into RAM for later `insn_read`.
  `init_6143()` performs 6143-only hardware setup: disables interrupts, configures DMA mode/pipeline delay/EOC/fifo flags, and resets calibration relay state.
- Integration role:
  `pcimio_auto_attach()` enables PCI resources, allocates `ni_private`, attaches MITE, sets `devpriv` feature flags from `reg_type`, allocates all MITE rings, runs M-series/6143 special init, requests IRQ, calls `ni_E_init()`, then installs `buf_change` hooks on DMA-backed subdevices.
  `pcimio_detach()` frees IRQ, rings, MITE, MMIO mapping, and common counter state.
- Dependencies visible here: `comedi_pci`, `ni_stc.h`, `mite.h`, endian helpers, and the shared included common implementation.
- Risks/study notes:
  correctness heavily depends on the board table and `reg_type` bits, because the common file dispatches many hardware behaviors from those flags;
  EEPROM init directly manipulates MITE window registers, so ordering matters;
  some boards use `alt_route_name`, so routing support may intentionally alias another board’s route table.

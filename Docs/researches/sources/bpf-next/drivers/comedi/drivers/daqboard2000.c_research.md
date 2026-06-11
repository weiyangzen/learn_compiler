# Research: sources/bpf-next/drivers/comedi/drivers/daqboard2000.c

Source group: `group-001203-fc8c8c9a8d5e`
Grouped report: `Docs/researches/groups/group-001203-fc8c8c9a8d5e_research.md`

## `sources/bpf-next/drivers/comedi/drivers/daqboard2000.c`
- Purpose: PCI driver for IOtech DAQBoard/2000 family, including FPGA firmware loading, simple AI/AO, and 8255-based DIO.
- Important symbols/configuration: huge MMIO register map for acquisition, DAC, trigger, DIO, timers, DMA, and CPLD/firmware programming. `db2k_boardtypes[]` distinguishes AO channel count. Firmware filename is fixed as `daqboard2000_firmware.bin`.
- Dependencies: Comedi PCI core, `comedi_8255`, PLX9080 register definitions, firmware loader (`comedi_load_firmware()`), MMIO/PLX reset logic.
- Integration role: `db2k_auto_attach()` enables PCI, maps PLX and board MMIO BARs, allocates subdevices, loads FPGA firmware into the CPLD/FPGA path, initializes ADC/DAC state, and exposes AI/AO plus a callback-backed 8255 subdevice.
- Risks: heavily reverse-engineered and incomplete. Comments admit many capabilities are not understood; DMA stop, timer/counter init, and DAC disarm helpers are placeholders. AI implementation is conservative single-conversion logic with repeated scan-list programming. Firmware load path is complex and essential; without firmware the device is nonfunctional.
- Study notes: separate the file into two concerns: FPGA bring-up (`db2k_load_firmware()` and helpers) and the limited runtime data path (`db2k_ai_insn_read()`, `db2k_ao_insn_write()`). The register comments are a major part of the usable documentation here.

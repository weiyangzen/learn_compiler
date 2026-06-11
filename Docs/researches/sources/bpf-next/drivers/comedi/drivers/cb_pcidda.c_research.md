# Research: sources/bpf-next/drivers/comedi/drivers/cb_pcidda.c

Source group: `group-001203-fc8c8c9a8d5e`
Grouped report: `Docs/researches/groups/group-001203-fc8c8c9a8d5e_research.md`

## `sources/bpf-next/drivers/comedi/drivers/cb_pcidda.c`
- Purpose: PCI-DDA series analog-output-focused Comedi PCI driver with two 8255 DIO blocks and EEPROM-driven per-range calibration.
- Important symbols/configuration: `cb_pcidda_board`/`cb_pcidda_boards[]` choose AO channel count and resolution; `cb_pcidda_ranges` exposes six AO ranges. Serial control registers `DACALIBRATION1/2` drive EEPROM and caldacs through software bit-banging.
- Dependencies: Comedi PCI core, `comedi_8255`. Uses port I/O only; no interrupts or DMA.
- Integration role: `cb_pcidda_auto_attach()` enables PCI, allocates 3 subdevices, initializes AO and two 8255s, bulk-reads the 128-word EEPROM into `eeprom_data[]`, and primes channel calibration. AO writes call `cb_pcidda_calibrate()` when the requested range changes.
- Risks: only simple AO writes are supported; no buffered/commanded AO. Calibration indexing is opaque and entirely EEPROM-layout-dependent (`index = 2 * range + 12 * channel`). Serial routines have no explicit error handling, locking, or timing validation beyond ordered `outw_p()` sequences.
- Study notes: the calibration story is the main logic. Follow `cb_pcidda_read_eeprom()`, `cb_pcidda_calibrate()`, and `cb_pcidda_ao_insn_write()` together; the AO path is small but depends on cached `ao_range[]` to avoid unnecessary recalibration.

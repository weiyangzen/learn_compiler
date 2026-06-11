# Research: sources/bpf-next/drivers/comedi/drivers/ni_at_ao.c

Source group: `group-001206-9454b852226c`
Grouped report: `Docs/researches/groups/group-001206-9454b852226c_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_at_ao.c`
Purpose: ISA Comedi driver for AT-AO-6/10 analog-output boards with basic DIO and calibration DAC programming. It is register-centric and exposes AO, 8-bit DIO, and internal calibration subdevices.

Important symbols/configuration: `ATAO_CFG1/2/3_*` macros describe the board’s multiplexed register groups and serial lines for calibration DACs. `atao_ao_insn_write()` writes AO values after `comedi_offset_munge()` because hardware expects two’s-complement encoding. `atao_calib_insn_write()` bit-bangs DAC8800 TrimDAC programming via `ATAO_CFG2_SDATA/SCLK` and channel-select strobe macros.

Dependencies/integration: Uses legacy ISA Comedi APIs and a local 8254 pacer instance for reset/setup, but no async/streaming interface is implemented here. The attach path chooses AO range from `it->options[3]`, matching board jumper configuration.

Risks/study notes: Channel 0 AO writes temporarily switch to register group 2 via `atao_select_reg_group()`, so later maintenance must preserve that side effect. The EEPROM subdevice is declared unused despite detailed calibration comments, so calibration persistence is intentionally incomplete in this file. DIO direction is grouped as low nibble/high nibble, not per-bit.

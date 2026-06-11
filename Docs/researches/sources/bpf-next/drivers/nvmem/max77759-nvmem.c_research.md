# Research: sources/bpf-next/drivers/nvmem/max77759-nvmem.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/max77759-nvmem.c`
Purpose: exposes MAX77759 PMIC user storage through the MAXQ command protocol as an EEPROM-like NVMEM device.

Important symbols: `MAX77759_NVMEM_SIZE` is derived from opcode packet limits minus the 3-byte command header; `max77759_nvmem_reg_read()` and `_write()` build MAXQ command/response buffers and verify echoed protocol headers/payloads.

Dependencies/integration: depends on the parent MFD driver exporting `struct max77759` and `max77759_maxq_command()`. Registers `NVMEM_TYPE_EEPROM` with `ignore_wp = true`.

Risks/study notes: protocol validation is strict `memcmp()` against echoed bytes, so any firmware-side framing change breaks access. Capacity is bounded by transport framing, not by a separate storage geometry register.

# Research: sources/bpf-next/drivers/media/radio/si470x/radio-si470x-i2c.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/si470x/radio-si470x-i2c.c`
- Purpose: I2C transport backend for Si470x devices, layering register I/O and IRQ-driven RDS collection under the shared common core.
- Key symbols/config: `si470x_get_register()/set_register()/get_all_registers()` map the chip’s wraparound register window onto I2C transfers; `si470x_i2c_interrupt()` handles STC completion and RDS block extraction; module params `radio_nr`, `rds_buf`, `max_rds_errors`.
- Dependencies/integration: uses the exported common-core helpers and templates, optional reset GPIO, threaded IRQs, and standard I2C driver registration with OF matching.
- Risks/study notes: assumes a valid IRQ is provided and uses it for both tune completion and RDS; suspend/resume only flips power state and does not visibly restore full config; buffer overflow handling deliberately drops oldest RDS data.

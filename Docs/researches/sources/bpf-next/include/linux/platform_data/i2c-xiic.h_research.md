# Research: sources/bpf-next/include/linux/platform_data/i2c-xiic.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/i2c-xiic.h`
Purpose: Xilinx IIC platform data for auto-adding child I2C devices when bus numbering is not known early. Key symbols: `struct xiic_i2c_platform_data { num_devices, *devices }`. Integration role is driver probe-time registration of `i2c_board_info` entries. Risks/study: `devices` points to immutable board-info data; incorrect `num_devices` or stale board info creates the wrong child topology.

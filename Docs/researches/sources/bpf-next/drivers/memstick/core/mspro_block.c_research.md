# Research: sources/bpf-next/drivers/memstick/core/mspro_block.c

Source group: `group-002278-4edd9e645502`
Grouped report: `Docs/researches/groups/group-002278-4edd9e645502_research.md`

## `sources/bpf-next/drivers/memstick/core/mspro_block.c`
- Purpose: MemoryStick Pro block driver; much thinner than `ms_block.c` because it relies on card-exposed attributes instead of building a legacy FTL in software.
- Key symbols/deps/integration: sysfs attribute parsing/display (`mspro_sys_attr`, `mspro_block_read_attributes`, `mspro_block_attr_show_*`), request protocol handlers (`h_mspro_block_transfer_data`, `h_mspro_block_wait_for_ced`), interface negotiation (`mspro_block_switch_interface`), and blk-mq disk setup (`mspro_block_init_disk`); integrates memstick core, sysfs, blk-mq, and host capabilities (`MEMSTICK_CAP_PAR4/PAR8`).
- Risks/study notes: request flow is still single-outstanding-request and callback-driven; attribute decoding mixes raw copies with selective endian conversion, so new attribute consumers must be careful; good comparison point against `ms_block.c` to separate “legacy flash management” from “host/card transport”.

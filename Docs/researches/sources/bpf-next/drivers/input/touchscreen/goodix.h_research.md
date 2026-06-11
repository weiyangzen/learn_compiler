# Research: sources/bpf-next/drivers/input/touchscreen/goodix.h

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/goodix.h`
- Purpose: shared register map, constants, enums, state structs, and cross-file function prototypes for the legacy Goodix driver plus firmware-upload support.
- Important symbols: register definitions for config, request, ID, backup-ref, and boot/upload control; `enum goodix_irq_pin_access_method`; `struct goodix_chip_data`; `struct goodix_ts_data` fields covering regulators, GPIOs, config cache, pen/input state, and firmware-upload buffers.
- Dependencies/integration: included by `goodix.c` and `goodix_fwupload.c`; function declarations define the boundary between main runtime driver and firmware-upload/request handling.
- Risks/study notes: `goodix_ts_data` is a large mutable cross-file state bag; many runtime assumptions are implicit through fields like `firmware_name`, `load_cfg_from_disk`, `bak_ref`, and `config`.

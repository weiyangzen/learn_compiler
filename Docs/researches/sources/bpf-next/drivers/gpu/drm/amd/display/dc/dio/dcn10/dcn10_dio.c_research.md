# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_dio.c

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_dio.c`
- Purpose: Minimal DCN10 DIO memory power control object.
- Important symbols: `dcn10_dio_mem_pwr_ctrl()` clears `DIO_MEM_PWR_CTRL` and optionally forces I2C light sleep via `I2C_LIGHT_SLEEP_FORCE`. `dcn10_dio_construct()` binds context and function table.
- Dependencies/integration: Implements `struct dio_funcs` from `dio.h`; direct MMIO via `reg_helper.h`.
- Risks/study notes: Writing `DIO_MEM_PWR_CTRL` to zero before optionally setting one bit is blunt and assumes other bits should be cleared.

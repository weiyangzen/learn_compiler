# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/wl18xx.h

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/wl18xx.h`
Private wl18xx family header with minimum firmware version, command-buffer size, descriptor/link/station capacities, private driver state, FW status private/status layouts for two firmware ABI variants, static-data private layout, and clock config enum/structs. Integration role is central shared ABI/state definition across `main.c`, `tx.c`, boot status conversion, and debug/stat sizing. Risks/study notes: `wl18xx_fw_status` vs `wl18xx_fw_status_8_9_1` selection is runtime-version dependent; `cmd_buf` size must be large enough for every wl18xx command path.

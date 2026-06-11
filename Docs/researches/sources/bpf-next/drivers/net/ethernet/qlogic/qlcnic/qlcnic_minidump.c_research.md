# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_minidump.c

Source group: `group-002628-ed28241e9a5a`
Grouped report: `Docs/researches/groups/group-002628-ed28241e9a5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_minidump.c`
- Purpose: implements firmware/minidump template handling and dump capture for QLogic `qlcnic` 82xx/83xx devices. It parses packed template entries, dispatches per-opcode dump handlers, fetches templates from firmware or flash, validates checksum, and captures dump payloads into `fw_dump->data`.
- Important symbols: packed template/layout types (`qlcnic_dump_entry`, `qlcnic_common_entry_hdr`, `__crb/__ctrl/__cache/__mem/...`), opcode enum `qlcnic_minidump_opcode`, handler tables `qlcnic_fw_dump_ops` and `qlcnic_83xx_fw_dump_ops`, template helpers (`qlcnic_*_cache_tmpl_hdr_values`, `qlcnic_*_get_saved_state`, `qlcnic_*_get_cap_size`), and capture entrypoints `qlcnic_fw_cmd_get_minidump_temp()`, `qlcnic_dump_fw()`, `qlcnic_83xx_get_minidump_template()`.
- Dependencies: heavily relies on low-level register/flash/DMA helpers from `qlcnic.h`, `qlcnic_hw.h`, and `qlcnic_83xx_hw.h` such as `qlcnic_ind_rd/wr`, mailbox commands, flash lock/read APIs, `dma_alloc_coherent`, and adapter state in `struct qlcnic_adapter` / `struct qlcnic_fw_dump`.
- Integration role: this is the driver’s crash/diagnostic data path. Firmware exposes a template; this file turns that template into ordered hardware reads/writes and emits a uevent (`FW_DUMP=<netdev>`) when capture completes.
- Risks: several handlers return `u32` but use negative errno returns (`-EINVAL`, `-EIO`), so failure is signaled indirectly via size mismatch and skip logic; `qlcnic_dump_ctrl()` keeps `timeout` outside per-op iterations, so repeated poll ops can inherit previous wait count; `qlcnic_read_memory_test_agent()` does `ret += 16` instead of `*ret += 16`, which looks like a pointer-arithmetic bug but currently has no useful effect because success returns `mem->size`; flash/DMA fallback paths depend on template version bits and saved-state indices being correct.
- Study notes: the template format is hardware ABI-like and endian-sensitive; `cap_mask` controls which entry classes are captured; 83xx adds poll/mux2/pollrdmwr opcodes and optional PEX DMA reads, while 82xx relies on test-agent memory reads and explicit flash locking.

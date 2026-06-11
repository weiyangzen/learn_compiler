# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/coredump.c

Source group: `group-002721-8c67a5e6d94e`
Grouped report: `Docs/researches/groups/group-002721-8c67a5e6d94e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/coredump.c`
- Purpose: defines firmware crash dump memory layouts per hardware/bus and builds/submits devcoredump payloads.
- Important symbols/config:
  - Large static register section tables and `ath10k_mem_region` arrays encode safe dumpable memory/register windows for each chip variant.
  - `hw_mem_layouts[]` maps `(target_version, hw_rev, bus)` to the correct memory layout.
  - `ath10k_coredump_build()` emits the binary dump file with TLVs for registers, Copy Engine state, and RAM data.
- Dependencies/integration:
  - Consumes `struct ath10k_fw_crash_data` from `struct ath10k`.
  - Called from recovery/error handling in `core.c`; publishes dump through Linux `dev_coredumpv()`.
  - Honors global `ath10k_coredump_mask` to include/exclude dump classes.
- ABI/binary relevance:
  - Output format is explicit: header `struct ath10k_dump_file_data` plus `struct ath10k_tlv_dump_data` records.
  - Memory layout tables are effectively hardware ABI knowledge; offsets/ranges must match target silicon behavior.
- Risks:
  - Incorrect register section tables can hang buses or read invalid windows; comments already note deliberately skipped regions for this reason.
  - `ath10k_coredump_destroy()` assumes `fw_crash_data` exists; callers must match create/destroy lifecycle carefully.
  - RAM dump size is derived from region lengths plus headers, so layout changes directly affect memory pressure.
- Study notes:
  - `_ath10k_coredump_get_mem_layout()` is the raw selector; `ath10k_coredump_get_mem_layout()` additionally gates on `ATH10K_FW_CRASH_DUMP_RAM_DATA`.
  - `ath10k_core_copy_target_iram()` in `core.c` relies on these layouts for IRAM recovery support.

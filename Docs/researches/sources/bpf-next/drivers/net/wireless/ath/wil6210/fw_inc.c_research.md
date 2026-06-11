# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/fw_inc.c

Source group: `group-002769-12e6232bbbb0`
Grouped report: `Docs/researches/groups/group-002769-12e6232bbbb0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/fw_inc.c`
- Core firmware and board-file parser/loader. It validates file headers and CRCs, parses record streams, extracts metadata, and writes firmware data into device memory.
- Main entry points are `wil_request_firmware()`, `wil_request_board()`, `wil_fw_verify_file_exists()`, plus the internal pipeline `wil_fw_verify()` -> `wil_fw_process()` -> `wil_fw_handle_record()`.
- Important handlers: `fw_handle_comment()` parses capabilities/concurrency/board-file metadata; `fw_handle_data()` / `fw_handle_fill()` / `fw_handle_direct_write()` / `fw_handle_gateway_data{,4}()` perform actual MMIO writes when `load=true`.
- Dependencies include Linux firmware and CRC32 APIs, address validation via `wmi_buffer_block()`, raw MMIO helpers from `main.c`/`fw.c`, and cfg80211 concurrency translation.
- Integration role is early-device bringup: `pcie_bus.c` uses it for parse-only capability discovery, and `main.c` uses it during reset to load firmware and optional board data.
- Risks: metadata comments are partially “best effort” while load records fail hard; board-file loading trusts addresses/max sizes learned from the firmware comment record; gateway operations poll a busy bit with a short timeout and can fail on slow/unexpected hardware state.
- Study notes: the load-vs-parse split is deliberate. Parse-only mode still updates `wil->fw_capabilities`, `wil->fw_version`, board-file info, and iface concurrency.

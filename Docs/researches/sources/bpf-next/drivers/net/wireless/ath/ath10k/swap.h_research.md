# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/swap.h

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/swap.h`
- Purpose: code-swap on-wire/in-memory format definitions and public entry points.
- Important symbols: blob size/magic constants, `ath10k_swap_code_seg_tlv`, `ath10k_swap_code_seg_tail`, `ath10k_swap_code_seg_hw_info`, `ath10k_swap_code_seg_info`, and the init/configure/release APIs.
- Configuration: hardware metadata supports up to 16 segment addresses, but software currently supports only 1 actual segment.
- Dependencies: endian types, DMA address type, and `struct ath10k_fw_file`.
- Integration role: ABI between firmware code-swap blobs, host parser/allocation logic, and BMI configuration writes.
- Risks/study notes: the split between `NUM_MAX` and `NUM_SUPPORTED` is easy to misuse. Hardware info is little-endian and must be written exactly as firmware expects.

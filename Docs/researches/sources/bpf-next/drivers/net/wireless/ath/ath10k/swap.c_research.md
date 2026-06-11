# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/swap.c

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/swap.c`
- Purpose: firmware code-swap support, allowing parts of firmware code to live in host memory to reduce target IRAM requirements.
- Important symbols: `ath10k_swap_code_seg_{alloc,fill,init,configure,release,free}()`. `fill()` parses a TLV-like swap blob and extracts a terminal BMI write address.
- Configuration: only one swap segment is supported despite arrays sized for a larger hardware format. Allocation is rounded to 2 bytes and capped by `ATH10K_SWAP_CODE_SEG_BIN_LEN_MAX`.
- Dependencies: ath10k core/BMI/debug, DMA coherent allocation, and swap blob/layout definitions from `swap.h`.
- Integration role: transforms a firmware-supplied code-swap binary into DMA-coherent host memory, then writes segment metadata to target memory during boot.
- Risks/study notes: parser trust boundary is here. It validates TLV lengths and magic trailer but ignores the per-item `address` field entirely. The comment in `release()` notes ownership cleanup is probably in the wrong layer, which is a maintenance smell.

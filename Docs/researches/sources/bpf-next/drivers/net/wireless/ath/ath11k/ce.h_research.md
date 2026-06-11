# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/ce.h

Source group: `group-002729-2ac2fc84fba6`
Grouped report: `Docs/researches/groups/group-002729-2ac2fc84fba6_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/ce.h`
- Purpose: Public CE definitions shared across ath11k transport/core code.
- Important symbols/config: CE feature flags (`CE_ATTR_BYTE_SWAP_DATA`, `CE_ATTR_DIS_INTR`, `CE_ATTR_FLAGS`), pipe direction constants (`PIPEDIR_*`), register addresses for CE interrupt enable registers, `struct service_to_pipe` and `struct ce_pipe_config` shared with firmware, plus runtime structures `ath11k_ce_ring`, `ath11k_ce_pipe`, and `ath11k_ce`.
- Dependencies: Linux DMA/SKB/tasklet primitives and ath11k HP timer/shadow infrastructure via included types.
- Integration role: `core.h` embeds `struct ath11k_ce`; hardware tables in `ce.c` and hardware params in `core.c` point at these structures; QMI startup sends `ce_pipe_config`/`service_to_pipe` equivalents to firmware.
- Risks: Several structs are ABI-like with firmware (`service_to_pipe`, `ce_pipe_config`), so layout/endianness changes are unsafe. `CE_COUNT_MAX` bounds all pipe arrays even though actual count varies by hardware.
- Study notes: The comments are useful: they clarify host-relative pipe directions and the src/dest/status ring indexing invariants.

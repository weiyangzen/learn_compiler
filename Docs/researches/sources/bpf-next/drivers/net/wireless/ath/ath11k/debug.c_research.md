# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/debug.c

Source group: `group-002729-2ac2fc84fba6`
Grouped report: `Docs/researches/groups/group-002729-2ac2fc84fba6_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/debug.c`
- Purpose: Logging implementation for info/error/warn and optional debug/hexdump tracing.
- Important symbols/config: `ath11k_info`, `ath11k_err`, `ath11k_warn`; under `CONFIG_ATH11K_DEBUG`, `__ath11k_dbg` gates debug messages by `ath11k_debug_mask` and always emits tracepoints, while `ath11k_dbg_dump` formats 16-byte hex lines and also pushes tracing data.
- Dependencies: Kernel logging, tracing hooks from `trace.h`, and `ath11k_debug_mask` defined in `core.c`.
- Integration role: Used everywhere in the driver for user-visible logs and tracepoint-backed debug diagnostics.
- Risks: Warn logging is rate-limited but info/error are not; noisy call sites could still spam logs. `ath11k_dbg_dump` can emit large buffers when enabled.
- Study notes: The split between console gating and unconditional tracepoint emission is useful when debugging performance-sensitive paths.

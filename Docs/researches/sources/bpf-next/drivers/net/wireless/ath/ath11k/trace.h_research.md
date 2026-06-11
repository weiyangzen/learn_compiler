# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/trace.h

Source group: `group-002736-8d8a120c7456`
Grouped report: `Docs/researches/groups/group-002736-8d8a120c7456_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/trace.h`
Purpose: ath11k tracepoint declarations for packet logs, RX descriptors, WMI traffic, diagnostics, power-save timing, and formatted driver logs.

- Important symbols/config:
  - When `CONFIG_ATH11K_TRACING` is off, `TRACE_EVENT`/`DEFINE_EVENT` are redefined to no-op inline functions so callers compile away cleanly.
  - `TRACE_SYSTEM` is `ath11k`; `ATH11K_MSG_MAX` limits formatted debug message size to 400.
  - Declares trace events:
    - `ath11k_htt_pktlog`
    - `ath11k_htt_ppdu_stats`
    - `ath11k_htt_rxdesc`
    - `ath11k_wmi_cmd`
    - `ath11k_wmi_event`
    - `ath11k_log_dbg`
    - `ath11k_log_dbg_dump`
    - `ath11k_wmi_diag`
    - `ath11k_ps_timekeeper`
  - `DECLARE_EVENT_CLASS(ath11k_log_event)` plus `DEFINE_EVENT` instances for error/warn/info formatted logs.
  - Ends with `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` and `#include <trace/define_trace.h>`, the standard Linux generation mechanism.
- Dependencies:
  - Linux tracepoint framework, `core.h`, and runtime helpers like `dev_name`, `dev_driver_string`, `memcpy`, and `vsnprintf`.
- Integration role:
  - Gives structured observability for firmware messages, packet metadata, and internal logging without hardwiring everything to printk.
  - Dynamic arrays allow binary payload capture for userspace tracing tools.
- Risks:
  - Payload-copying tracepoints can carry significant data volume; enabling them in hot paths may be expensive.
  - `ath11k_log_dbg` truncation is guarded only by `WARN_ON_ONCE` if `vsnprintf` exceeds `ATH11K_MSG_MAX`; long messages lose data.
  - Trace schema changes affect userspace tooling that parses event fields.
- Study notes:
  - Focus on `TP_PROTO`, `TP_STRUCT__entry`, and `TP_fast_assign` to understand exactly what each tracepoint preserves.
  - The no-op macro fallback is important for understanding why call sites need no `#ifdef` guards.

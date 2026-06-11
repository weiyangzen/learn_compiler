# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_tuning.c

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_tuning.c`
- Purpose: defines and applies per-platform tuning register-programming tables for GT-wide, engine, and LRC-context state.
- Important symbols: three `xe_rtp_entry_sr` arrays (`gt_tunings`, `engine_tunings`, `lrc_tunings`) express match rules plus register actions; `xe_tuning_init()` allocates active-bit tracking, and the `xe_tuning_process_*()` functions feed tables into `xe_rtp_process_to_sr()`. `xe_tuning_dump()` prints active entries.
- Dependencies/integration: depends on RTP rule/action macros, platform/version match helpers, GT/engine register-save areas (`reg_sr`, `reg_lrc`), and exported KUnit-visible process helpers. This is policy data plus small glue, not the low-level register writer itself.
- Risks/study notes: correctness depends on platform/version rules being ordered and precise; actions include GT MMIO and context-image register programming, so mixing the wrong table into the wrong stage would be hazardous. The active-bit arrays let later debug dumping explain which tunings matched.

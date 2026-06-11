# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_cmtg.c

Source group: `group-001648-331e94aa6205`
Grouped report: `Docs/researches/groups/group-001648-331e94aa6205_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cmtg.c`
- Purpose: sanitizes inherited CMTG (Common Primary Timing Generator) hardware state. The driver does not manage CMTG for runtime use yet; it only detects and disables it when safe.
- Important symbols/configuration: local `struct intel_cmtg_config` tracks whether CMTG A/B are enabled and whether transcoders A/B are in secondary mode. `intel_cmtg_has_cmtg_b()` gates the second generator to Xe2_LPD+, and `intel_cmtg_has_clock_sel()` gates clock-select programming to display version 14+.
- Core logic: `intel_cmtg_get_config()` reads `TRANS_CMTG_CTL_{A,B}` and `TRANS_DDI_FUNC_CTL2()` secondary-mode bits. `intel_cmtg_disable_requires_modeset()` refuses disable on older platforms if a transcoder is secondary. `intel_cmtg_sanitize()` reads, logs, and disables only when the sequence is safe without a modeset.
- Dependencies/integration: depends on display power gating (`with_intel_display_power_if_enabled`), transcoder availability macros, MMIO helpers, and display feature checks like `HAS_CMTG()` / `HAS_TRANSCODER()`.
- Risks: the file explicitly documents an unsupported case: if disabling CMTG would require a modeset, the driver currently leaves the inherited state alone. That means sanitize is intentionally incomplete until proper state tracking and sequencing are added.
- Study notes: this file is narrowly scoped. The interesting part is not runtime orchestration but the conservative sanitize policy and the early-call requirement before PLL shutdown.

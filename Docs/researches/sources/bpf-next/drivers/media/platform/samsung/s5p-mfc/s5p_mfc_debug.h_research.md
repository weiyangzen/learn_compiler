# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_debug.h

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_debug.h`
- Purpose: local debug/logging macro layer.
- Important symbols: runtime `mfc_debug_level`, `mfc_debug`, `mfc_err`, `mfc_err_limited`, `mfc_info`, plus enter/leave helpers.
- Dependencies/integration: used broadly across driver sources; debug output is controlled by the module parameter defined in `s5p_mfc.c`.
- Risks/study notes: uses raw `printk`; debug paths include function and line, which is useful for tracing but not rate-limited except for `mfc_err_limited`.

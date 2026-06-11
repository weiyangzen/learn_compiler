# Research: sources/bpf-next/sound/core/pcm_trace.h

Source group: `group-004209-7f9402d57a49`
Grouped report: `Docs/researches/groups/group-004209-7f9402d57a49_research.md`

## `sources/bpf-next/sound/core/pcm_trace.h`
- Purpose: tracepoint definitions for runtime pointer/XRUN/app pointer debugging under `CONFIG_SND_PCM_XRUN_DEBUG`.
- Important trace events: `hwptr` records pointer reads with IRQ/non-IRQ context and current ring-buffer geometry; `xrun` records XRUN state with current hw pointer/base; `hw_ptr_error` records categorized pointer anomalies; `applptr` records application pointer movement with current avail/period/buffer sizes.
- Integration role: `pcm_lib.c` conditionally defines `CREATE_TRACE_POINTS` and emits these traces from `snd_pcm_update_hw_ptr0()`, `__snd_pcm_xrun()`, `hw_ptr_error(...)`, and `pcm_lib_apply_appl_ptr()`.
- Observability value: these tracepoints are the main structured diagnostics for pointer wrap, lost interrupts, skipped hardware positions, and user appl_ptr updates.
- ABI/tooling relevance: trace-only, but useful for BPF/ftrace/perf consumers inspecting ALSA timing path behavior.
- Risks/study notes: event payloads read live runtime fields; interpretation requires understanding playback vs capture avail semantics and `boundary`/`hw_ptr_base` logic from `pcm_lib.c`.

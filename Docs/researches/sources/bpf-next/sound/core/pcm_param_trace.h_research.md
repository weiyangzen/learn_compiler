# Research: sources/bpf-next/sound/core/pcm_param_trace.h

Source group: `group-004209-7f9402d57a49`
Grouped report: `Docs/researches/groups/group-004209-7f9402d57a49_research.md`

## `sources/bpf-next/sound/core/pcm_param_trace.h`
- Purpose: tracepoint definitions for PCM hardware-parameter refinement/debugging when `CONFIG_SND_DEBUG` enables `pcm_param_trace.h` inclusion with trace points.
- Important trace events: `hw_mask_param` logs mask-valued parameter changes; `hw_interval_param` logs interval-valued parameter changes. Both include card/device/subdevice, stream direction, parameter type, rule index, total rule count, and before/after state.
- Configuration labeling: `hw_param_labels` enumerates all supported `SNDRV_PCM_HW_PARAM_*` names used by `__print_symbolic`.
- Integration role: used in `pcm_native.c` around constraint refinement and rule application; lets developers inspect which rule or direct constraint changed which hw param.
- ABI/tooling relevance: this is kernel trace instrumentation rather than userspace ABI, but it materially affects observability of constraint solver behavior.
- Risks/study notes: only active in debug builds; trace payload copies 8 `u32` words of mask state, so it assumes the relevant visible portion of `snd_mask` is represented there.

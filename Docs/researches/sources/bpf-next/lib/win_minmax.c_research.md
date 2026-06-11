# Research: sources/bpf-next/lib/win_minmax.c

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/win_minmax.c`
- Purpose: constant-space, constant-time sliding-window min/max tracker implementing Kathleen Nichols’ three-sample algorithm.
- Important symbols: `minmax_subwin_update()`, `minmax_running_max()`, `minmax_running_min()`. The `struct minmax`/`struct minmax_sample` contract comes from `linux/win_minmax.h`; `minmax_reset()` is external.
- Dependencies/config: minimal; depends only on the public minmax header and module export support.
- Integration role: reusable utility for networking/control algorithms that need rolling extrema without retaining the whole window.
- Risks: semantics assume monotonically advancing `u32` timestamps and subtraction-based window age checks. Behavior around timestamp wrap or very irregular sampling must be understood by callers. Accuracy is approximate by design, especially under monotonic trends.
- Study notes: the key invariant is that `s[0]`, `s[1]`, `s[2]` track best/second/third candidates spaced across the window so stale winners can age out cheaply.

# Research: sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp-debug.c

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp-debug.c`
Debugfs and lightweight performance instrumentation for the ST BDISP blitter. It records per-request hardware timing (`bdisp_dbg_perf_begin/end`), pretty-prints node/register state through many `bdisp_dbg_dump_*()` helpers, exposes debugfs files via `DEFINE_SHOW_ATTRIBUTE(...)`, and uses `pm_runtime_resume_and_get()` in `regs_show()` before reading registers. Integration role is postmortem/inspection tooling for `struct bdisp_dev`, `struct bdisp_node`, and `struct bdisp_request`. Risks: debug snapshots appear unsynchronized against concurrent job updates, register dumping is best-effort and returns success even if wakeup fails, and the debugfs surface exposes detailed hardware/request state to readers; study it to understand the BDISP node format without needing the hardware execution path.

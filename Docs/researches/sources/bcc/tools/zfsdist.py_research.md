# Research: sources/bcc/tools/zfsdist.py

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/bcc/tools/zfsdist.py`
Purpose: ZFS analogue of `xfsdist`, summarizing latency histograms for read/write/open/fsync operations. Important symbols/configuration: same `start`/`dist` pattern and `trace_entry`/`trace_return(op)` helpers, with runtime attachment choosing among `zpl_iter_*`, `zpl_aio_*`, or legacy `zpl_*` symbols based on `BPF.get_kprobe_functions`. Dependencies/integration: BCC symbol discovery to adapt to different ZFS interface generations, plus standard histogram printing and optional PID filter/time-unit conversion. Risks/study notes: symbol-selection logic is the key compatibility mechanism; otherwise it shares the same per-thread timestamp-collision assumption and dynamic-probe fragility as `xfsdist`.

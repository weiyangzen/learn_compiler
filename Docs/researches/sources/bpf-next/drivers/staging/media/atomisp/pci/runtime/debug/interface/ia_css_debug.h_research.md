# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/debug/interface/ia_css_debug.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/debug/interface/ia_css_debug.h`
Main CSS debug/tracing interface. It defines verbosity levels, parameter-dump flags, enter/leave/log/error macros, `dbg_level`, low-level `ia_css_debug_vdtrace()`, and a broad set of dump/inspection APIs for binaries, streams, frames, GAC/SP/FIFO state, ISP params, sleep/debug mode, DMA channel toggling, and hang analysis. Integration role is pervasive observability infrastructure. Study note: because many macros expand to trace calls unconditionally gated only by `dbg_level`, debug overhead and log volume can be substantial.

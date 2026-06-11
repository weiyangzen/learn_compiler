# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/debug/interface/ia_css_debug_pipe.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/debug/interface/ia_css_debug_pipe.h`
Declares internal debug helpers for dumping pipeline graphs: prologue/epilogue, per-stage dump, SP raw-copy output dump, and stream-config dump. It depends on frame/stream public types and `ia_css_pipeline.h`, so it is specialized debug support for visualizing pipe composition. No implementation is shown here; actual emitted format must be studied elsewhere.

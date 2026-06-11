# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_trace_event.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_trace_event.h`
**Purpose:** defines tracepoints for memory/debug/power telemetry. **Key symbols:** `TRACE_EVENT(camera_meminfo)`, `camera_debug`, `ipu_cstate`, `ipu_pstate`, plus the required `TRACE_INCLUDE_*` footer. **Deps/integration:** standard Linux tracepoint infrastructure with `strscpy`; consumed by runtime paths such as ISP power transitions. **Risks/study notes:** fixed-size 24-byte string fields truncate names/messages; trace formatting is stable API-like output for tooling, so field order and naming matter.

# Research: sources/bpf-next/drivers/usb/chipidea/trace.h

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/trace.h`
- Purpose: tracepoint schema for ChipIdea device-mode logging and TD/TRB lifecycle inspection.
- Important symbols: `TRACE_SYSTEM chipidea`, `ci_log` trace event, `CHIPIDEA_MSG_MAX`, event class `ci_log_trb`, and concrete events `ci_prepare_td`/`ci_complete_td`.
- Dependencies/integration: depends on `ci.h`, `udc.h`, and `linux/usb/chipidea.h`; used by device-mode code and materialized by `trace.c`.
- Risks/study notes: the TRB/TD event prints token-derived total bytes and status directly from DMA descriptors, so it is useful for queue debugging but tied tightly to internal TD layout and endpoint descriptor validity.

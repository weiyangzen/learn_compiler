# Research: sources/bpf-next/include/trace/events/error_report.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/error_report.h`
- Purpose: tracepoint support for standardized end-of-error-report notifications from kernel debugging/error detectors.
- Important symbols/configuration: `enum error_detector` currently includes KFENCE, KASAN, and WARN; the enum list is exported and remapped via the `error_detector_list` macro. The only event here is `error_report_end`.
- Dependencies: `linux/tracepoint.h`.
- Integration role: offers a subsystem-neutral hook fired after an error report is printed, keyed by detector type and a pseudo-unique `id`.
- Risks: the `id` meaning is detector-specific by design, so cross-detector consumers cannot treat it as a uniform identifier. The “Always end the list with an `EMe`” comment signals macro-maintenance sensitivity.
- Study notes: this file is intentionally tiny and acts as shared infrastructure for multiple bug-reporting systems.

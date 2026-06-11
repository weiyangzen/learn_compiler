# Research: sources/bpf-next/drivers/hv/mshv_trace.h

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv_trace.h`
Purpose: tracepoint declarations for major `mshv` lifecycle, hypercall, VP execution, memory, ioeventfd, routing, and GPA intercept events.

Important symbols/configuration: `TRACE_SYSTEM mshv`, include path/file overrides for out-of-tree placement under `drivers/hv`, and a broad event set such as `mshv_create_partition`, `mshv_hvcall_dispatch_vp`, `mshv_map_user_memory`, `mshv_assign_ioeventfd`, and `mshv_handle_gpa_intercept`. Several tracepoints encode pointers or decoded access-type characters for easier analysis.

Dependencies/integration: used throughout the driver via `trace_mshv_*` calls. Depends on types from `hyperv/hvhdk.h` and `mshv_root.h`-visible structs referenced in fields.

Risks: trace event fields must stay synchronized with call sites and struct types. Pointer-valued fields can aid debugging but are not stable identifiers. Because the header includes `<trace/define_trace.h>` outside the include guard, build inclusion order matters as usual for kernel trace headers.

Study notes: this file is useful as an index of important state transitions and failure points in the subsystem.

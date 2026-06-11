# Research: sources/bpf-next/sound/hda/controllers/intel_trace.h

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/controllers/intel_trace.h`
Purpose: tracepoint definition header for Intel controller PM lifecycle events.

Important symbols/configuration:
- Declares event class `hda_pm` with field `dev_index`.
- Instantiates `azx_suspend`, `azx_resume`, `azx_runtime_suspend`, `azx_runtime_resume`.

Dependencies:
- Linux tracepoint infrastructure and `struct azx`.

Integration role:
- Consumed by `intel.c` via `#define CREATE_TRACE_POINTS` to emit PM traces.

Risks:
- Only captures card index; debugging deeper PM issues still requires surrounding logs/state.

Study notes:
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE intel_trace` explain the Makefile include-path special case.

# Research: sources/bpf-next/include/trace/events/sof_intel.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/sof_intel.h`
- Purpose: Intel-specific SOF tracepoints around HDA IRQs, firmware IPCs, D0I3C power-state register updates, and DSP PCM/stream status.
- Important symbols/configuration: `sof_intel_ipc_firmware_template` generates both firmware response and initiated events; other events log IRQ source/status, HDA stream index/position, and DSP stream IRQ checks.
- Dependencies/integration/risk/study notes: depends on Intel HDA and SOF device structures; complements `sof.h` by instrumenting platform transport/control details. Useful study angle is pairing these with the generic SOF events to follow firmware command/interrupt causality.

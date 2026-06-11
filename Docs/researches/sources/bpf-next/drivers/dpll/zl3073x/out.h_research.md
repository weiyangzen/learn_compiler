# Research: sources/bpf-next/drivers/dpll/zl3073x/out.h

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/out.h`
Purpose: output-state representation plus inline decoding of output mode/control bits. Important symbols: `struct zl3073x_out`, `zl3073x_out_clock_type_get/set()`, `zl3073x_out_signal_format_get()`, `zl3073x_out_is_diff()`, `zl3073x_out_is_ndiv()`, `zl3073x_out_synth_get()`. Integration/risk: these helpers are used in property generation, DPLL pin registration, and output frequency math, so they encode key ABI assumptions about output signaling modes.

# Research: sources/bpf-next/include/trace/events/pwm.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/pwm.h`
Purpose: traces PWM waveform/state conversion, hardware I/O, and state apply/get operations. Important symbols/configuration: helper macros standardize common `pwmchip%u.%u` identity fields, waveform field expansion (`__field_pwmwf`) and printing, while concrete events cover waveform round-to/from-hardware, raw read/write, and state-level `pwm_apply`/`pwm_get`. Dependencies: `linux/pwm.h` and `linux/tracepoint.h`. Integration role: provides a uniform trace ABI across PWM drivers while still allowing raw hardware-format pointer exposure via `wfhw`. Risks/study notes: the macro-heavy layout hides field expansion details, and `wfhw` is an opaque pointer so true hardware format semantics remain outside the trace schema.

# Research: sources/bpf-next/kernel/irq/autoprobe.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/autoprobe.c`
Legacy IRQ autodetection support: `probe_irq_on()` arms probe-capable unassigned IRQs, waits for longstanding/spurious interrupts, and returns a candidate bitmask; `probe_irq_mask()` and `probe_irq_off()` finalize and identify triggered lines while clearing probe state. It depends on `irq_desc` iteration, chip `irq_set_type()`/startup hooks, and serialized global probing via `probing_active`. Risks are explicit in design: probing is heuristic, time-based, and can overlap poorly with modules or noisy hardware.

# Research: sources/bpf-next/drivers/gpio/gpio-sloppy-logic-analyzer.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-sloppy-logic-analyzer.c`
- Purpose: last-resort GPIO sampler that captures fast input snapshots into a debugfs blob, intended for isolated-CPU diagnostic use rather than precise logic analysis.
- Important symbols/config: `gpio_la_poll_priv`, `delay_ns`, measured `acq_delay`, `sample_data` and `meta_data` blobs, `trigger` file accepting raw byte pairs for masked trigger waits.
- Dependencies/integration: platform driver obtains a GPIO array named `"probe"`, creates a global debugfs root and per-device subdirectories, requires non-sleeping GPIO descriptors.
- Risks: capture disables local IRQs and preemption for the whole acquisition; timing is explicitly approximate; buffer size is user-controlled and sampling is capped to 8 probes so each sample fits in one byte.
- Study notes: trigger matching compares `(state & mask) == value` for each two-byte step; `capture` recreates the `sample_data` debugfs blob after acquisition and frees any trigger program.

# Research: sources/bpf-next/drivers/sh/intc/balancing.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/intc/balancing.c`
- Purpose: optional hardware IRQ auto-distribution support for SH-X3-style balancing-capable controllers.
- Key symbols/config: per-IRQ `dist_handle[]`; `intc_balancing_enable()`, `intc_balancing_disable()`, and `intc_set_dist_handle()`.
- Dependencies/integration: hooks into generic enable/disable paths in [`chip.c`](sources/bpf-next/drivers/sh/intc/chip.c) and derives distribution register handles from mask-register metadata.
- Risks: no-op if the IRQ/controller lacks a distribution register; behavior depends entirely on correct descriptor metadata.
- Study notes: this is deliberately small because it piggybacks on the generic handle/register-function machinery.

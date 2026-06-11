# Research: sources/bpf-next/kernel/irq/devres.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/devres.c`
Managed-resource wrappers around IRQ APIs: `devm_request_threaded_irq()` / `devm_request_any_context_irq()` pair request/free with device lifecycle and centralize contextual error logging; other helpers manage descriptor ranges, generic chips, and irq domains. The integration role is ergonomic driver support built on top of devres and core irq allocators. Study note: wrapper semantics are mostly thin, so underlying IRQ behavior still comes from core APIs; main added risk is only matching the same `(irq, dev_id)` when manually freeing.

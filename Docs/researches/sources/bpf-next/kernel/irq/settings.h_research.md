# Research: sources/bpf-next/kernel/irq/settings.h

Source group: `group-003916-e4b4293ff535`
Grouped report: `Docs/researches/groups/group-003916-e4b4293ff535_research.md`

## `sources/bpf-next/kernel/irq/settings.h`
- Purpose: internal accessor layer over `irq_desc->status_use_accessors`, preventing direct use of legacy IRQ setting macros and centralizing bit operations.
- Important symbols: remapped internal enum constants (`_IRQ_*`), poison macros redefining public names to `GOT_YOU_MORON`, and inline predicates/setters such as `irq_settings_can_request()`, `irq_settings_is_level()`, `irq_settings_set_trigger_mask()`, `irq_settings_is_hidden()`.
- Dependencies: `irq_desc`, trigger-type bit definitions, and callers throughout genirq.
- Integration role: low-level consistency layer used across the IRQ core to keep descriptor state manipulation centralized and grep-able.
- Risks: no locking in these accessors; callers must provide synchronization. The poison macros are intentionally hostile and will break code that uses old names directly.
- Study notes: this header is small but high leverage; many state transitions in other files are just wrappers around these helpers.

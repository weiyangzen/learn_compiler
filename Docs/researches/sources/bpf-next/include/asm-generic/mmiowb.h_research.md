# Research: sources/bpf-next/include/asm-generic/mmiowb.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/mmiowb.h`
- Purpose: generic tracking for MMIO write barriers across spinlock handoff.
- Key symbols/config: `mmiowb_set_pending`, `mmiowb_spin_lock`, `mmiowb_spin_unlock`, per-CPU `mmiowb_state`; active only with `CONFIG_MMIOWB`.
- Dependencies/integration: tied to `mmiowb()` implementation, spinlock hooks, and MMIO accessors calling `mmiowb_set_pending()`.
- Risks/study notes: this header only tracks pending writes; correctness depends on archs selecting `ARCH_HAS_MMIOWB` and wiring actual `mmiowb()` behavior.

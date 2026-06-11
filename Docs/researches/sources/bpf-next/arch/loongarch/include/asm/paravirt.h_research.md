# Research: sources/bpf-next/arch/loongarch/include/asm/paravirt.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/paravirt.h`
- Purpose/keys: declares paravirt init hooks `pv_ipi_init()`, `pv_time_init()`, `pv_spinlock_init()` with zero-return stubs when disabled.
- Deps/role: provides an architecture-local entry surface for KVM/paravirt support without forcing callers to sprinkle config guards.
- Risks/notes: behavior is entirely external when enabled; this header only defines the call contract.

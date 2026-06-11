# Research: sources/bpf-next/arch/mips/include/asm/smp-ops.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/smp-ops.h`
- Purpose: abstracts platform-specific SMP operations behind `struct plat_smp_ops`.
- Important symbols/configuration: function table covers IPI send, secondary boot, CPU prep, hotplug, and kexec; helpers `register_up_smp_ops`, `register_vsmp_smp_ops`, `register_cps_smp_ops` are config-gated and return `-ENODEV` when unavailable.
- Integration: common MIPS SMP core calls through `mp_ops` while individual platforms register one implementation.
- Risks/study notes: most helpers assume `mp_ops` has been registered before use. The design is intentionally minimalistic but leaves null-function risks to initialization order.

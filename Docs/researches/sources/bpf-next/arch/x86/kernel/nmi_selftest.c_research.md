# Research: sources/bpf-next/arch/x86/kernel/nmi_selftest.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/nmi_selftest.c`
- Purpose: boot-time self-test for NMI IPI delivery, covering remote and local APIC-sent NMI vectors.
- Important symbols/config: `nmi_selftest()`, `test_nmi_ipi()`, `test_nmi_ipi_callback()`, `nmi_unk_cb()`, `nmi_fail`, `nmi_ipi_mask`. Success/failure is encoded with `SUCCESS/FAILURE/TIMEOUT`.
- Dependencies/integration: registers temporary handlers via `register_nmi_handler()` on `NMI_LOCAL` and `NMI_UNKNOWN`, sends IPIs using `__apic_send_IPI_mask(..., NMI_VECTOR)`, and uses cpumask mutation as the completion signal.
- Risks: timeout-based polling (`udelay(1)` up to 1 second) is simplistic; if handler unregister happens after timeout, diagnosis is limited. The unknown-NMI handler intentionally absorbs stray NMIs during testing.
- Study notes: useful as an executable example of NMI handler registration ordering (`NMI_FLAG_FIRST`) and APIC NMI delivery expectations.

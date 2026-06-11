# Research: sources/bpf-next/arch/arm64/kvm/emulate-nested.c

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/emulate-nested.c`
- Purpose: core nested-virtualization sysreg trap router for arm64 KVM. It builds a lookup from trapped sysreg encodings to coarse-grained trap controls (CGT), fine-grained traps (FGT), optional filters, and backing sysreg-table indices, then uses that metadata at runtime to decide local emulation vs reinjection into a guest hypervisor.
- Important symbols/config:
  `enum trap_behaviour`, `struct trap_bits`, `enum cgt_group_id`, `union trap_config`, `encoding_to_cgt[]`, `encoding_to_fgt[]`, `non_0x18_fgt[]`, `sr_forward_xa`, `populate_nv_trap_config()`, `populate_sysreg_config()`, `triage_sysreg_trap()`, `kvm_emulate_nested_eret()`, `kvm_inject_nested_*()`.
  The `trap_config` bit-packing is ABI-like internal metadata: CGT id, FGT group, trap bit, polarity, filter, and sysreg table index.
- Dependencies/integration:
  depends on KVM sysreg helpers, ESR decoding, PMU helpers, nested EL2 state (`HCR_EL2`, `HCRX_EL2`, `CNTHCTL_EL2`, `CPTR_EL2`, `MDCR_EL2`), xarray storage, and tracepoints.
  `handle_exit.c`/sysreg trap paths eventually consult this via `triage_sysreg_trap()`.
- Risks:
  giant static encoding tables are easy to drift from ARM ARM definitions; range macros are explicitly warned as dangerous because sysreg encoding space is not always architecturally contiguous.
  FGT polarity/reserved-bit validation is subtle; wrong masks can silently misroute traps or create false UNDEF/nested injections.
  Recursive combo controls are guarded, but only shallowly validated at init.
- Study notes:
  read in three passes: init-time table population/validation, runtime FGT+CGT evaluation, then nested exception entry/ERET emulation.
  The CNTHCTL/E2H sanitization helpers and PMU `check_mdcr_hpmn()` are the best examples of “architectural rule translated into code.”

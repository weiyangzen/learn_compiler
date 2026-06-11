# Research: sources/bpf-next/arch/mips/kvm/hypcall.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/hypcall.c`
- Purpose: minimal hypercall decode/dispatch for KVM/MIPS.
- Important symbols/config: `kvm_mips_emul_hypcall()` decodes `inst.co_format.code`, only code `0` maps to `EMULATE_HYPERCALL`; `kvm_mips_handle_hypcall()` reads call number from `$v0` and args from `$a0-$a3`; `kvm_mips_hypercall()` currently returns `-KVM_ENOSYS`.
- Dependencies/integration: plugs into guest-exit handling path via `EMULATE_HYPERCALL` / `RESUME_GUEST`.
- Risks/study notes: interface exists but implementation is intentionally stubbed. ABI expansion would need careful numbering and argument/result rules.

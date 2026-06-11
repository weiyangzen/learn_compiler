# Research: sources/bpf-next/arch/powerpc/kvm/book3s_exports.c

Source group: `group-000828-86613d0591ab`
Grouped report: `Docs/researches/groups/group-000828-86613d0591ab_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_exports.c`
A minimal export file that exposes Book3S trampoline entry symbols to other kernel code depending on which KVM backends are compiled.

- Important symbols/configuration:
  - `EXPORT_SYMBOL_GPL(kvmppc_hv_entry_trampoline)` under `CONFIG_KVM_BOOK3S_HV_POSSIBLE`.
  - `EXPORT_SYMBOL_GPL(kvmppc_entry_trampoline)` under `CONFIG_KVM_BOOK3S_PR_POSSIBLE`.
- Dependencies:
  - Purely build/config driven by Book3S KVM config options.
- Integration role:
  - Makes assembly entry trampolines link-visible across compilation units/modules.
- Risks:
  - No runtime logic here; the only real coupling is config-symbol correctness.
- Study notes:
  - This file is a visibility shim, not behavior.

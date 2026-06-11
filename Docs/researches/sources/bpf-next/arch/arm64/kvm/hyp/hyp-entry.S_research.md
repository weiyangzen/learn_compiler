# Research: sources/bpf-next/arch/arm64/kvm/hyp/hyp-entry.S

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/hyp-entry.S`
- Purpose: EL2 exception vector and trap front-end for hyp mode, including guest trap fast paths and Spectre-hardened vector generation.
- Important symbols/config:
  trap labels `el1_sync`, `el1_irq`, `el1_error`, `el2_sync`, `el2_error`;
  vector table `__kvm_hyp_vector`;
  hardened vector sets `__bp_harden_hyp_vecs`;
  macros `valid_vect`, `invalid_vect`, `hyp_ventry`, `generate_vectors`.
- Dependencies/integration:
  routes guest HVC fast-path SMCCC workarounds, generic guest traps to `__guest_exit`, unexpected EL2 exceptions to `kvm_unexpected_el2_exception`, and supports runtime branch patching for Spectre mitigations.
- Risks:
  vector preamble size is build-asserted because runtime patching depends on exact layout.
  fast HVC handling intentionally bypasses full exit for workaround calls; that path must preserve guest-visible semantics.
- Study notes:
  this is the first code hit on EL2 exceptions; pair it with `entry.S` to understand full control flow.

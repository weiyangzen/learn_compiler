# Research: sources/bpf-next/arch/x86/kvm/mmu/tdp_iter.c

Source group: `group-000938-d17f19cfe87c`
Grouped report: `Docs/researches/groups/group-000938-d17f19cfe87c_research.md`

## `sources/bpf-next/arch/x86/kvm/mmu/tdp_iter.c`
- Purpose: implements preorder traversal over TDP page tables.
- Important symbols: `tdp_iter_start()`, `tdp_iter_restart()`, `tdp_iter_next()`, `spte_to_child_pt()`, plus internal stepping helpers `try_step_down()`, `try_step_side()`, and `try_step_up()`.
- Dependencies/integration: depends on `struct tdp_iter` from `tdp_iter.h`, SPTE helpers from `spte.h`, and RCU-safe SPTE reads.
- Risks: iterator correctness hinges on recomputing `sptep` from `gfn|gfn_bits`, rereading SPTEs before descending, and restart behavior after yield. Bugs here would miswalk whole trees.
- Study notes: the iterator is intentionally traversal-only; mutation policy lives in `tdp_mmu.c`.

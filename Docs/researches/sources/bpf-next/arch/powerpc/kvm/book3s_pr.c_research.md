# Research: sources/bpf-next/arch/powerpc/kvm/book3s_pr.c

Source group: `group-000830-7a5e12d9ff3d`
Grouped report: `Docs/researches/groups/group-000830-7a5e12d9ff3d_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_pr.c`
- Purpose: main implementation of Book3S PR KVM, where the guest runs in problem state rather than hypervisor mode.
- Important symbols/config: vcpu lifecycle (`kvmppc_core_vcpu_create_pr`, `kvmppc_vcpu_run_pr`, `kvmppc_core_vcpu_load_pr/put_pr`), shadow-vcpu sync (`kvmppc_copy_to_svcpu`, `kvmppc_copy_from_svcpu`), exit handling (`kvmppc_handle_exit_pr`), MMU fault path, lazy ext/facility handling, TM save/restore, and the `kvm_ops_pr` table. Many paths are gated by `CONFIG_PPC_BOOK3S_64`, `CONFIG_PPC_TRANSACTIONAL_MEM`, and CPU feature bits.
- Dependencies/integration: central coordinator for PR assembly stubs, Book3S MMU backends, RTAS/PAPR handlers, tracepoints, facility emulation, and KVM core request/memslot hooks. It sets architectural policy such as unsupported radix-on-P9 host mode and shadow MSR composition.
- Risks: very stateful. Shadow MSR, split-real PC fixups, lazy FP/VMX/VSX ownership, TM state, magic-page mappings, and software shadow page tables all interact; a missed sync often manifests as wrong guest architectural state rather than an immediate crash.
- Study notes: the highest-value reading path is `kvmppc_vcpu_run_pr()` -> assembly run loop -> `kvmppc_handle_exit_pr()`. The page-fault path in `kvmppc_handle_pagefault()` explains most PR MMU behavior.

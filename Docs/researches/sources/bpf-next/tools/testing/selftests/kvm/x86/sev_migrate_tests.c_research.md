# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/sev_migrate_tests.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/sev_migrate_tests.c`
Purpose: exercises SEV encrypted-context move/copy APIs, including migration chains, mirror creation, parameter validation, and lock/race stress. Important symbols: `sev_vm_create()`, `aux_vm_create()`, `__sev_migrate_from()`, `__sev_mirror_create()`, plus scenario functions for migration, locking, mirror restrictions, and mixed move/copy flows. Dependencies/integration: depends on SEV helper routines (`sev_vm_init`, `sev_es_vm_init`, `sev_vm_launch`) and KVM caps `KVM_CAP_VM_MOVE_ENC_CONTEXT_FROM` / `KVM_CAP_VM_COPY_ENC_CONTEXT_FROM`. Risks/study notes: many assertions are errno-based ABI checks; lifecycle semantics matter a lot here, e.g. migrated-from VMs are expected to become unusable and mirror VMs allow only a small command subset.

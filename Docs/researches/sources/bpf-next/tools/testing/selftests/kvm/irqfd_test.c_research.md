# Research: sources/bpf-next/tools/testing/selftests/kvm/irqfd_test.c

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/irqfd_test.c`
- Purpose: stress test for `KVM_IRQFD` assignment/deassignment semantics across two VMs and a racing secondary thread, especially around eventfd reuse and the asymmetry between assign and deassign rules.
- Dependencies/integration: uses `kvm_util.h`, in-kernel IRQ chips via `vm_create_with_one_vcpu()`, raw `__kvm_irqfd()` for expected-error probing, and `eventfd`/`pthread` concurrency. Key symbols are the per-role GSI bases and the `done`/`__eventfd` globals.
- Risks/study: the race is intentional, so some “unexpected” outcomes are accepted (`EBADF`, `EBUSY`, occasional success after close/recreate). This file is more about ABI invariants under churn than guest execution.

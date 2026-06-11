# Research: sources/bpf-next/virt/kvm/async_pf.c

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/virt/kvm/async_pf.c`
Implements KVM asynchronous page fault handling using a per-vCPU queue plus workqueue execution. Important symbols are `kvm_async_pf_init/deinit`, `kvm_async_pf_vcpu_init`, `async_pf_execute()`, `kvm_setup_async_pf()`, `kvm_check_async_pf_completion()`, and `kvm_clear_async_pf_completion_queue()`, all of which coordinate arch hooks, mm pinning, and completion/wakeup. Risks are mostly lifetime/ordering related: work items can complete while teardown races, and the sync-vs-async build path changes behavior.

# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/smm_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/smm_test.c`
Purpose: validates SMM entry/exit and save/restore, including SMM interaction with nested VMX/SVM execution. Important symbols: real-mode `smi_handler` bytes, `sync_with_host()`, `self_smi()`, nested `l2_guest_code()`, and staged host loop that injects SMI and repeatedly save/restores vCPU state. Dependencies/integration: uses `setup_smram()`, `inject_smi()`, nested allocation helpers, and `vcpu_save_state()` / `vcpu_load_state()`. Risks/study notes: the staged protocol is fragile by design; several stages are expected to be “eaten” by SMM, and the test deliberately avoids save/restore at one specific in-SMM point before later doing so.

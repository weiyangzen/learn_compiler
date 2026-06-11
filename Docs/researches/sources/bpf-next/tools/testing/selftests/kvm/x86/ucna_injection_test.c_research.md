# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/ucna_injection_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/ucna_injection_test.c`
Purpose: validates userspace injection of UCNA machine checks, CMCI delivery gating, and bank-register visibility inside the guest. Important symbols: sync IDs for the two injections and GP path, `inject_ucna()`, `setup_mce_cap()`, guest CMCI/GP handlers, and `struct thread_params` mapping guest globals into host HVA space. Dependencies/integration: depends on `KVM_X86_SETUP_MCE`, `KVM_X86_SET_MCE`, LAPIC setup, MCE MSRs, and host-supported MCG capability probing. Risks/study notes: it distinguishes “error recorded in bank MSRs” from “interrupt delivered,” and explicitly tests that enabling/disabling `MCG_CMCI_P` and `MCI_CTL2_CMCI_EN` changes only the signaling behavior.

# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/x86/memstress.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/memstress.c`
- Purpose: x86-specific nested-virtualization extension for generic memstress tests, bouncing L1 guests into L2 before running the common memory-stressing guest code.
- Important symbols/config: `memstress_l2_guest_code()`, asm label `memstress_l2_guest_entry`, `l1_vmx_code()`, `l1_svm_code()`, `memstress_nested_pages()`, `memstress_setup_ept_mappings()`, `memstress_setup_nested()`.
- Dependencies/integration/risk/study notes: depends on generic `memstress_guest_code()` plus VMX/SVM helpers, nested MMU mapping, and TDP. Risk is architecture assumptions: requires TDP and 1G EPT mappings, picks VMX vs SVM from host CPUID, and hardcodes small L2 stack size. Study as a bridge layer between generic memstress and nested-x86 plumbing.

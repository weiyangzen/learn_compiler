# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/riscv/ucall.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/riscv/ucall.c`
- Purpose: RISC-V ucall backend using `KVM_EXIT_RISCV_SBI` and a custom selftests SBI extension.
- Key symbols: `ucall_arch_get_ucall()`, switch over `run->riscv_sbi.function_id` handling `KVM_RISCV_SELFTESTS_SBI_UCALL` and `KVM_RISCV_SELFTESTS_SBI_UNEXP`.
- Dependencies/integration: pairs with SBI calls from guest code in `riscv/processor.c`.
- Risks/study notes: unexpected traps immediately dump vCPU state and assert, so the SBI function ID space is part of the testing ABI.

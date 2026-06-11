# Research: sources/bpf-next/tools/testing/selftests/powerpc/mm/bad_accesses.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/bad_accesses.c`
Walks many synthetic invalid addresses and verifies fault classification: `bad_access()` traps `SIGSEGV` via `sigsetjmp`, records `si_code`/`si_addr`, and accepts only `SEGV_MAPERR` in valid kernel-virtual ranges or `SEGV_BNDERR` otherwise. It depends on `using_hash_mmu()` and page-size/MMU mode to derive `kernel_virt_end`; main study note is that the address-generation logic is architecture-policy aware rather than generic bounds checking.

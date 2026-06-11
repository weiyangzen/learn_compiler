# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/loongarch/exception.S

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/loongarch/exception.S`
- Purpose: LoongArch guest exception entry code for TLB refill and general exception handling.
- Key symbols: `handle_tlb_refill`, `handle_exception`, macros `save_gprs` / `restore_gprs`.
- Dependencies/integration: `handle_exception` saves registers into the `ex_regs` layout expected by C `route_exception()` in `processor.c`; refill handling relies on LoongArch CSR/TLB instructions and page-table conventions.
- Risks/study notes: alignment is critical (`.balign 4096`). The exception stack pointer is pulled from `LOONGARCH_CSR_KS1`, so CSR setup in the C backend must stay consistent.

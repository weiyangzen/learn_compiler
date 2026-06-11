# Research: sources/bpf-next/arch/arm64/include/asm/processor.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/processor.h`
Purpose: core arm64 task/thread architecture state definitions. Major content includes user VA sizing macros, `thread_struct` with FPSIMD/SVE/SME/MTE/PAuth/GCS fields, vector-length helpers, hardened-usercopy whitelist calculation, TLS selection, `start_thread*()` register initialization, TTBR0/TTBR1 address classification, prefetch helpers, and prctl glue for SVE/SME/PAC/tagged addresses. Risks: `thread_struct` layout is security- and ABI-sensitive, `arch_thread_struct_whitelist()` assumes zero padding in `uw`, and `start_thread_common()` requires the final-frame metadata invariants to already hold.

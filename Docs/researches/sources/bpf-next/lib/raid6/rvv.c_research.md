# Research: sources/bpf-next/lib/raid6/rvv.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/raid6/rvv.c`
- Purpose: RISC-V Vector (RVV) RAID-6 syndrome generation and XOR-syndrome update implementations, unrolled for 1/2/4/8 vector groups.
- Important symbols: `raid6_rvv{1,2,4,8}_gen_syndrome_real()` and `_xor_syndrome_real()`; final `RAID6_RVV_WRAPPER(1|2|4|8)` emits exported `struct raid6_calls` instances.
- Dependencies/config: includes `rvv.h`; explicitly errors if compiled with `__riscv_vector` enabled because the file manages vector ISA usage manually via inline asm `.option arch,+v`. Uses `vsetvli` to discover runtime vector length `vl`.
- Integration role: architecture-specific RAID-6 backend analogous to NEON/SSE families, with wrappers handling vector-context enter/exit and registration.
- Risks: loop increments assume `bytes` is compatible with `nsize * unroll`; correctness depends on vector state being disabled for the compiler but enabled inside asm blocks. Register allocation is manual across large asm blocks, especially in 8-way unrolls.
- Study notes: algorithm mirrors standard RAID-6 GF recurrence: P is XOR of data, Q is repeated multiply-by-2 in GF(2^8) plus XOR. The “left side optimization” in XOR paths updates Q without rereading old data blocks left of the modified window.

# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-arm.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-arm.h`
- Purpose: ARM32 backend glue: defines signature encoding, memory barriers, section metadata emitters, abort stubs, and instantiates all ARM32 rseq templates.
- Important symbols/config: `RSEQ_SIG`, `rseq_smp_*`, `RSEQ_ASM_DEFINE_TABLE`, `RSEQ_ASM_DEFINE_EXIT_POINT`, `RSEQ_ASM_STORE_RSEQ_CS`, `RSEQ_ASM_CMP_CPU_ID`, `RSEQ_ASM_DEFINE_ABORT`.
- Dependencies/integration: included from `rseq.h` when `__ARMEL__` is set. Pulls in `rseq-arm-bits.h` four times for CPU-ID/MM-CID and relaxed/release variants plus CPU-ID-none relaxed helpers.
- Risks: big-endian handling is subtle; comments explain BE8/BE32 tradeoffs. Wrong signature encoding would break kernel abort recognition or debugger tooling.
- Study notes: this file captures the non-negotiable metadata contract with the kernel/debuggers: `__rseq_cs`, `__rseq_cs_ptr_array`, and `__rseq_exit_point_array`.

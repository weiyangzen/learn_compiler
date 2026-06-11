# Research: sources/bpf-next/lib/crypto/riscv/sm3.h

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/riscv/sm3.h`
Dispatch wrapper for the RISC-V SM3 backend, guarded by `have_extensions` and vector/SIMD usability checks. It is conventional glue; review should focus on feature probing and vector-context boundaries rather than algorithm code.

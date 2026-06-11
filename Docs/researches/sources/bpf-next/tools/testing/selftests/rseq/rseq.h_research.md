# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq.h`
- Purpose: public userspace rseq API: ABI accessors, capability checks, generic wrappers that dispatch to architecture-specific inline asm implementations, and utility barriers/macros.
- Important symbols: `rseq_get_abi`, `rseq_current_cpu_raw`, `rseq_cpu_start`, `rseq_current_cpu`, `rseq_node_id_available`, `rseq_mm_cid_available`, `rseq_prepare_unload`, enums `rseq_mo` and `rseq_percpu_mode`, and generic wrappers like `rseq_addv`, `rseq_cmpeqv_storev`, `rseq_cmpeqv_trymemcpy_storev`.
- Dependencies/integration: includes `rseq-abi.h`, `compiler.h`, `rseq-thread-pointer.h`, then one architecture backend header. `param_test.c`, `slice_test.c`, and `syscall_errors_test.c` all consume this API.
- Risks: dispatch wrappers return `-1` for unsupported memory-order or mode combinations, so callers must choose valid combinations. Availability of fields like `node_id`/`mm_cid` depends on `rseq_size`, not just struct definition.
- Study notes: best top-level header for understanding intended usage: read current CPU/cid, enter an arch-specific critical section, and fall back when registration or field support is absent.

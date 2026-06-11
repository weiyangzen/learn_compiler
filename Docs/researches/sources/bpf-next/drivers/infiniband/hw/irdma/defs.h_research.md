# Research: sources/bpf-next/drivers/infiniband/hw/irdma/defs.h

Source group: `group-001991-cf42bcf20194`
Grouped report: `Docs/researches/groups/group-001991-cf42bcf20194_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/defs.h`
- Purpose: hardware/software contract header for IRDMA. It defines protocol constants, object limits, queue/ring rules, CQP/QP/CQ/AEQ/CEQ bitfields, opcode numbers, alignment values, and small endian access helpers.
- Important symbols/configuration:
  - Global capability/constants: `IRDMA_MAX_USER_PRIORITY`, `IRDMA_MAX_STATS_COUNT`, MTU limits, queue size limits, page sizes, feature bits such as `IRDMA_FEATURE_ATOMIC_OPS`, `IRDMA_FEATURE_SRQ`.
  - State/opcode enums: `enum irdma_protocol_used`, QP state constants, `enum irdma_cqp_op_type`, `IRDMA_CQP_OP_*`, `IRDMAQP_OP_*`.
  - Bitfield definitions used to pack WQEs and contexts: `IRDMA_CQPSQ_*`, `IRDMAQPC_*`, `IRDMAQPSQ_*`, `IRDMA_AEQE_*`, `IRDMA_CQ_*`, `IRDMA_QUERY_FPM_*`.
  - Ring-management macros: `IRDMA_RING_INIT`, `IRDMA_RING_MOVE_HEAD`, `IRDMA_RING_MOVE_TAIL`, fullness/free-space checks, SQ-specific reserved-space variants.
  - Access helpers: `set_64bit_val`, `get_64bit_val`, `set_32bit_val`, `get_32bit_val`.
- Dependencies visible here:
  - Relies on Linux kernel bit helpers and endian helpers (`GENMASK_ULL`, `BIT_ULL`, `cpu_to_le64`, `le64_to_cpu`, etc.), though those come from included kernel headers elsewhere.
  - The `FLD_LS_*`/`FLD_RS_*` macros depend on per-device `hw_shifts[]` and `hw_masks[]`, so actual field encoding is partly runtime-configured.
- Integration role:
  - `ctrl.c` uses this header almost everywhere; it is the source of truth for all byte offsets, field masks, queue capacities, and generation-specific encodings.
  - It is effectively the driver’s binary ABI description for firmware command formats and completion/event decoding.
- Risks:
  - Macro density is high, and many names differ only slightly; misuse would be hard to detect.
  - Some opcodes intentionally alias, e.g. `IRDMA_CQP_OP_GEN_AE` shares the same numeric value as `IRDMA_CQP_OP_FLUSH_WQES`; call sites must differentiate by field usage, not opcode alone.
  - `IRDMA_CQP_OP_UPLOAD_CONTEXT` is defined twice with the same value; harmless to preprocessing, but easy to miss during maintenance.
  - Ring macros encode reserved-space policy in preprocessor logic (`IRDMA_SQ_RING_FULL_ERR` reserves 257 quanta), so queue accounting bugs can arise if callers assume generic ring semantics.
  - Generation-specific IRD encodings (`*_GEN3` vs legacy) require callers to pick the correct mapping logic.
- Study notes:
  - Read this header as a map for `ctrl.c`: when you see `set_64bit_val(..., 24, hdr)`, the meaning comes from these mask definitions.
  - Focus first on opcode enums, ring macros, AEQ/CQ decode fields, and `IRDMAQPC_*` context fields; those drive most control flow.
  - The `FLD_LS_*`/`FLD_RS_*` macros show that not all fields are fixed compile-time masks; some are indexed through device tables, which matters for portability across hardware revisions.

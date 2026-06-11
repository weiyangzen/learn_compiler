# Research: sources/bpf-next/include/uapi/rdma/siw-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/siw-abi.h`
Software iWARP ABI with queue/create responses, MR registration request/response, alloc-context response, queue element formats (`siw_sqe`, `siw_rqe`), CQE/status/opcode enums, and CQ control flags. Important details are the fixed `SIW_MAX_SGE`, derived `SIW_MAX_INLINE`, and compile-time guard requiring at least two SGEs. Integration role is shared-memory queue definition for the siw provider; risks are tight compile-time coupling to queue element sizes and semantic overload of flags/opcodes between kernel and userspace.

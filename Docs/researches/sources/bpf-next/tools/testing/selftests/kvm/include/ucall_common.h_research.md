# Research: sources/bpf-next/tools/testing/selftests/kvm/include/ucall_common.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/ucall_common.h`
- Purpose: common ucall protocol: command enum, `struct ucall` payload layout, arch hook declarations, host-side retrieval helpers, and guest-side reporting/assert macros (`GUEST_SYNC*`, `GUEST_PRINTF`, `GUEST_ASSERT*`).
- Dependencies/integration: every arch-specific `ucall.h` plugs into this layer by defining transport details; tests use ucalls as the standard host/guest synchronization and failure-reporting path.
- Risks/study: payload ABI is fixed-width and bounded (`UCALL_MAX_ARGS`, `UCALL_BUFFER_LEN`); guest assertion reporting stores pointers/strings in `args`, so host decoding assumes identical guest/host address interpretation within the duplicated test binary model.

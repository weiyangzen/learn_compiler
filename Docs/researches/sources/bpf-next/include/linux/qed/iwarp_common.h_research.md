# Research: sources/bpf-next/include/linux/qed/iwarp_common.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/iwarp_common.h`
Very small iWARP HSI shim: includes `rdma_common.h` and defines only queue-page geometry, inline/WQE size limits, and active/passive mode constants. The key symbols are `IWARP_SHARED_QUEUE_PAGE_*`, `IWARP_REQ_MAX_INLINE_DATA_SIZE`, `IWARP_REQ_MAX_SINGLE_SQ_WQE_SIZE`, and `IWARP_MAX_QPS`. Integration role is as a limit/config header consumed by RDMA/iWARP code rather than a descriptor-layout file. Risk is low here, but these constants are capacity assumptions that must match firmware memory layout and queue builders.

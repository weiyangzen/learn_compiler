# Research: sources/bpf-next/include/uapi/linux/if_alg.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/if_alg.h`
Purpose: AF_ALG socket address and control-option definitions for the kernel crypto userspace interface.
Important symbols: `struct sockaddr_alg`, variable-length `struct sockaddr_alg_new`, `struct af_alg_iv`, socket options `ALG_SET_*`, and op selectors `ALG_OP_DECRYPT/ENCRYPT`.
Dependencies/integration: Includes `<linux/types.h>`; consumed by userspace using AF_ALG sockets for hash/cipher/compression operations.
Risks/study notes: The header explicitly documents the post-v4.12 variable-length algorithm-name extension, so code that needs long names should not use plain `sockaddr_alg`. `af_alg_iv` uses a counted flexible array, making allocation size part of the ABI contract.

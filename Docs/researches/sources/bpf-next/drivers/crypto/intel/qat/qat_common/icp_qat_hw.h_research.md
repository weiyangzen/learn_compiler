# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw.h`
Core hardware crypto/compression configuration header. It defines cipher/auth/compression enums, capability bitmasks, config-word builders, algorithm-specific state sizes, and content descriptor layout helpers.

`qat_algs.c` and compression code rely on this file to build hardware content descriptors, so it sits between Linux crypto semantics and firmware ABI fields. Risks/study notes: duplicated AES XTS key-size macros appear in the file, and many config builders depend on exact bit encodings across generations.

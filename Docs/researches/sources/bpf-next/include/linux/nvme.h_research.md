# Research: sources/bpf-next/include/linux/nvme.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/nvme.h`
- Purpose: the central NVMe protocol definition header covering identify/log structures, commands, completions, fabrics, auth, discovery, status codes, and many register/feature constants.
- Important symbols/config: transport/discovery constants, controller register offsets and bitfields, identify structs (`nvme_id_ctrl`, `nvme_id_ns`, ZNS/NVM variants), log structs, all major admin/I/O/fabrics/auth command structs, `struct nvme_command`, `struct nvme_completion`, status-code enums, helper macros like `NVME_CAP_*`, `nvme_lbaf_index()`, `nvme_is_fabrics()`, `nvme_is_write()`, and verbose-error stubs under `CONFIG_NVME_VERBOSE_ERRORS`.
- Dependencies/integration: depends only on common kernel types/uuid, but serves as the shared ABI and wire-format contract for every NVMe transport and much of block/storage code.
- Risks/study notes: this file is extremely ABI-sensitive; struct layout, endian types, and bitfield masks must match spec exactly. Many helpers assume command opcode conventions (for example odd opcode/fctype implying write), which is compact but non-obvious.

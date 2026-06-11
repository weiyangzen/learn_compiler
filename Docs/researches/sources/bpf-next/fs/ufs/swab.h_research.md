# Research: sources/bpf-next/fs/ufs/swab.h

Source group: `group-003681-2fdc2d5d398c`
Grouped report: `Docs/researches/groups/group-003681-2fdc2d5d398c_research.md`

## `sources/bpf-next/fs/ufs/swab.h`
Purpose: Endianness conversion layer for on-disk UFS fields.

Important symbols/configuration:
- `BYTESEX_LE` / `BYTESEX_BE` select filesystem byte order.
- `fs16_to_cpu`, `fs32_to_cpu`, `fs64_to_cpu` and inverse `cpu_to_fs*` convert `__fs16/__fs32/__fs64`.
- `fs16_add/sub` and `fs32_add/sub` perform endian-correct in-place arithmetic on on-disk fields.

Dependencies:
- `UFS_SB(sbp)->s_bytesex` from `ufs.h`.
- Kernel endian helpers like `le32_to_cpu`, `be64_to_cpu`.

Integration role:
- Used throughout UFS parsing and writeback code to make disk-layout structs portable across host endianness.

Risks:
- All correctness depends on `s_bytesex` being set before any field access.
- Helpers assume only big-endian or little-endian UFS; mixed/odd byte orders are explicitly unsupported.

Study notes:
- This header is foundational for almost every visible UFS source file.
- In-place add/sub helpers are especially relevant for bitmap/counter mutation code.

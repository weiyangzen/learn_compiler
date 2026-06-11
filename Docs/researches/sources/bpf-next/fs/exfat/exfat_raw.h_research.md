# Research: sources/bpf-next/fs/exfat/exfat_raw.h

Source group: `group-003565-90627227a086`
Grouped report: `Docs/researches/groups/group-003565-90627227a086_research.md`

## `sources/bpf-next/fs/exfat/exfat_raw.h`
- Purpose: raw on-disk exFAT constants and packed structure definitions.
- Important symbols: boot signatures, cluster sentinels like `EXFAT_EOF_CLUSTER`/`EXFAT_BAD_CLUSTER`, dentry type byte constants such as `EXFAT_FILE`, `EXFAT_STREAM`, `EXFAT_NAME`, attribute bits, and packed `struct boot_sector` and `struct exfat_dentry` unions.
- Dependencies: low-level types only; included by all implementation files that interpret on-disk metadata.
- Integration role: ABI boundary between kernel code and exFAT disk format.
- Risks/study notes: on-disk structures are `__packed` and little-endian. The split between `type` byte constants here and internal `TYPE_*` values in `exfat_fs.h` is important when reading control flow in directory code.

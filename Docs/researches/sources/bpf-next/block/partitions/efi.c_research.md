# Research: sources/bpf-next/block/partitions/efi.c

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/partitions/efi.c`
- Purpose: parses EFI GPT partition tables, validates headers/entry arrays, and exposes GPT partition metadata.
- Important symbols: `efi_crc32()`, `last_lba()`, `is_pmbr_valid()`, `is_gpt_valid()`, `find_valid_gpt()`, `utf16_le_to_7bit()`, `efi_partition()`.
- Configuration/behavior: `gpt` kernel command-line flag forces alternate-header probing even if PMBR checks fail; parser can consult `fops->alternative_gpt_sector`.
- Dependencies: CRC32, logical block size math, parser helpers, GPT on-disk structs from `efi.h`, EFI GUID helpers/string conversion.
- Integration role: populates partition bounds, RAID autodetect flags, `PARTUUID`, and sanitized `PARTNAME` metadata for GPT entries.
- Risks/study notes: header and entry CRCs, LBA bounds, and entry size are checked strictly; PMBR detection distinguishes protective vs hybrid MBR; UTF-16 names are downgraded naively to printable 7-bit ASCII.

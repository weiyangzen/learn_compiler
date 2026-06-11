# Research: sources/bpf-next/include/linux/purgatory.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/purgatory.h`
Purpose: exported symbols required by kexec purgatory code for SHA verification. Important symbols are `struct kexec_sha_region`, `purgatory_sha_regions[KEXEC_SEGMENT_MAX]`, and `purgatory_sha256_digest[SHA256_DIGEST_SIZE]`. Integration is binary/tooling relevant because symbol names and global visibility are explicitly required for kexec symbol lookup.

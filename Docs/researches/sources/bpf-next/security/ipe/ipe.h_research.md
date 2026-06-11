# Research: sources/bpf-next/security/ipe/ipe.h

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/ipe.h`
- Purpose: small public header for IPE-wide helpers and globals.
- Important symbols: `pr_fmt("ipe: ...")`, `ipe_sb()`, optional `ipe_bdev()`, optional `ipe_inode()`, `ipe_init_securityfs()`, `ipe_enabled`.
- Dependencies/config: includes `linux/lsm_hooks.h` and uses config guards for optional blob helpers.
- Integration role: lightweight include used across IPE implementation files.
- Risks/study notes: blob accessor declarations reflect only features compiled in, so code must stay within matching `#ifdef` blocks.

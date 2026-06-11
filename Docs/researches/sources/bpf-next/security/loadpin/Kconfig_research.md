# Research: sources/bpf-next/security/loadpin/Kconfig

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/loadpin/Kconfig`
Purpose: Kconfig surface for the LoadPin LSM. Important symbols/config: `SECURITY_LOADPIN`, `SECURITY_LOADPIN_ENFORCE`, and `SECURITY_LOADPIN_VERITY`, with dependencies on `SECURITY`, `BLOCK`, module decompression constraints, `DM_VERITY=y`, and `SECURITYFS`. Integration role: determines whether LoadPin builds, whether enforcement defaults on, and whether dm-verity trust-list support is compiled. Risks/study notes: comments document an important build-time incompatibility with compressed modules unless the kernel can decompress them.

# Research: sources/bpf-next/arch/x86/coco/core.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/coco/core.c`
Defines generic confidential-computing capability checks and address-bit transforms: `cc_platform_has()`, `cc_mkenc()`, `cc_mkdec()`, vendor/bitmask globals, host SNP flags, and CoCo RNG seeding via `RDRAND`. It depends on AMD `sev_status/sme_me_mask` conventions and Intel TDX semantics, so its key study point is the normalized abstraction layer over very different vendor encryption-bit meanings.

# Research: sources/bpf-next/arch/x86/lib/iomem.c

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/iomem.c`
Implements `memcpy_fromio`, `memcpy_toio`, and `memset_io` with two strategies: string-instruction based copies and bytewise unrolled copies when `cc_platform_has(CC_ATTR_GUEST_UNROLL_STRING_IO)` requests safer guest-visible IO patterns. It also integrates KMSAN by unpoisoning reads from devices and checking writes to devices. Dependencies include `readb`/`writeb`, `rep movs` inline asm, and confidential-computing platform attributes. Risk/study point: the choice to fall back to unrolled IO for some guest platforms is behaviorally important; `memset_io` still uses generic `memset` in the non-unrolled case and notes that IO pattern distortion is a known tradeoff.

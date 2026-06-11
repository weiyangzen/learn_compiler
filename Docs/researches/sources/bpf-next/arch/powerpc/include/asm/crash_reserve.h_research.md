# Research: sources/bpf-next/arch/powerpc/include/asm/crash_reserve.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/crash_reserve.h`
Purpose: crashkernel reservation helpers. It sets alignment and optionally declines generic IOMEM registration.
Key symbols/config: `CRASH_ALIGN` is `PAGE_SIZE`; `arch_add_crash_res_to_iomem()` returns `false` when generic reservation support is enabled.
Integration/risk/study: Small policy header; alignment is the only real arch-specific behavior shown.

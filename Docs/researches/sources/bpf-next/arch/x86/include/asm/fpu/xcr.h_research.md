# Research: sources/bpf-next/arch/x86/include/asm/fpu/xcr.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/fpu/xcr.h`
Wraps `xgetbv`/`xsetbv` and names the XCR indices used for enabled/in-use xfeature masks. It is low-level CPU control plumbing for XSAVE-managed features; callers must gate `xfeatures_in_use()` on `X86_FEATURE_XGETBV1` and avoid writing invalid masks.

# Research: sources/bpf-next/arch/x86/include/asm/fpu/xstate.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/fpu/xstate.h`
Defines XSAVE layout constants and high-level feature masks for user, supervisor, dynamic, guest-only, independent, and signal-frame-related xstate handling. It integrates policy around what gets allocated, restored, or exposed, and declares helpers like `xsaves/xrstors`, `xfd_enable_feature`, and dynamic-size static key plumbing; risks are mask composition errors and misunderstanding which features are eager, lazy, guest-only, or independent.

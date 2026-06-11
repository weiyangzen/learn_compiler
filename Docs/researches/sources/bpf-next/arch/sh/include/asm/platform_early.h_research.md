# Research: sources/bpf-next/arch/sh/include/asm/platform_early.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/platform_early.h`
- Purpose/key symbols: SH early-platform-driver registration/probing framework. Defines `sh_early_platform_driver`, registration/probe APIs, device classification helper, and `sh_early_platform_init*` macros using `early_param`.
- Dependencies/integration/risks: Integrates platform devices, runtime PM, slab, and boot command-line parsing. Risk is macro-driven static registration behavior differing between built-in and module builds.

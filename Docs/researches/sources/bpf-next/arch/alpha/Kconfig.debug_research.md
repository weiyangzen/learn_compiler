# Research: sources/bpf-next/arch/alpha/Kconfig.debug

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/Kconfig.debug`
- Purpose: Alpha debug/boot-compat Kconfig extras.
- Important symbols/config: `EARLY_PRINTK`, duplicated `ALPHA_LEGACY_START_ADDRESS` definitions with complementary dependencies/defaults, `MATHEMU`.
- Dependencies: `EARLY_PRINTK` depends on `ALPHA_GENERIC || ALPHA_SRM`; `MATHEMU` depends on `DEBUG_KERNEL && !SMP` for prompt visibility and otherwise defaults on.
- Integration role: controls early visibility and bootloader compatibility behavior, plus whether software FP completion lives in kernel or as module.
- Risks: the duplicated `ALPHA_LEGACY_START_ADDRESS` is intentional but easy to misread; it changes where the kernel expects to start, directly affecting legacy bootloader compatibility versus newer console requirements.
- Study notes: this file is more about boot/debug survivability than runtime features.

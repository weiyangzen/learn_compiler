# Research: sources/bpf-next/arch/arm64/include/asm/module.lds.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/module.lds.h`
- Purpose: extra linker-script fragments for arm64 modules.
- Key symbols/config: forces placeholder sections for `.plt`, `.init.plt`, ftrace trampolines, merges `.text.hot` under `CONFIG_KASAN_SW_TAGS`, and moves `.eh_frame` into `.init` when `CONFIG_UNWIND_TABLES`.
- Integration/risk/study: purely build/linker-facing; it prevents duplicate-section warnings and shapes module image layout seen by the loader.

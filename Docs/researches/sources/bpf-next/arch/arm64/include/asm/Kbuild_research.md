# Research: sources/bpf-next/arch/arm64/include/asm/Kbuild

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/Kbuild`
- Purpose: Declares generated/exported asm headers for arm64 kbuild.
- Important configuration: `syscall-y` lists syscall table headers; `generic-y` reuses generic headers; `generated-y` marks generated CPU/sysreg capability headers. Study note: this file shapes what lands in `usr/include`-style exports and generated dependency flow.

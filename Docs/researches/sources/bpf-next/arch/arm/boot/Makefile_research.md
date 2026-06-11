# Research: sources/bpf-next/arch/arm/boot/Makefile

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/Makefile`
- Purpose: boot artifact orchestration for ARM, turning `vmlinux` into `Image`, `zImage`, `xipImage`, `uImage`, and `bootpImage`.
- Important symbols/config: `ZRELADDR` derived from `CONFIG_PHYS_OFFSET + TEXT_OFFSET`, `UIMAGE_LOADADDR`, XIP-vs-non-XIP target logic, and the `check_for_multiple_loadaddr` guard for `uImage`.
- Dependencies/integration: feeds `boot/compressed`, `boot/bootp`, and `boot/dts`; exports `ZRELADDR`/`PHYS_OFFSET` to sub-makes; consumes `CONFIG_XIP_KERNEL` and `CONFIG_ZBOOT_ROM`.
- Risks/study notes: multiple possible load addresses break `uImage`; `ZRELADDR` is only computed when `CONFIG_PHYS_OFFSET` is set, so build-time vs runtime address derivation matters.

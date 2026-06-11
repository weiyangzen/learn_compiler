# Research: sources/bpf-next/arch/alpha/boot/main.c

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/boot/main.c`
- Purpose: simple Alpha bootloader path that reads `vmlinux` directly from firmware boot device rather than from a prebuilt BOOTP payload.
- Important symbols/config: `openboot`, `close`, `load`, `pal_init`, `runkernel`, `KERNEL_SIZE`, `START_ADDR`, `ZERO_PGE`.
- Dependencies: SRM callback APIs from `<asm/console.h>` and HWRPB/PAL helpers; generated `ksize.h`.
- Integration role: firmware-facing loader that opens boot device, reads kernel image into `START_ADDR`, copies kernel args into `ZERO_PGE`, and transfers control.
- Risks: `load()` explicitly does not implement non-empty `ENV_BOOTED_FILE`; the busy-wait after `runkernel()` is dead-path fallback. Less defensive relocation logic than `bootp.c`/`bootpz.c`.
- Study notes: this is the “direct device read” boot path; it is simpler because it does not handle compressed payload relocation logic.

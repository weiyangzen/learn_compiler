# Research: sources/bpf-next/arch/alpha/boot/head.S

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/boot/head.S`
- Purpose: Alpha boot assembly entry and low-level PAL/stack helpers.
- Important symbols/config: `__start`, `wrent`, `wrkgp`, `switch_to_osf_pal`, `tbi`, `halt`, `move_stack`.
- Dependencies: includes `<asm/pal.h>` and calls C entry `start_kernel`; `switch_to_osf_pal` is used by the C bootloaders.
- Integration role: provides the real reset/entry trampoline, register preservation around PAL switch, TLB invalidation helpers, and stack relocation used before copying kernel/initrd.
- Risks: register and stack discipline is exacting; `move_stack` copies the current stack page-by-page without higher-level safety checks. PAL interactions are architecture/firmware specific and non-portable.
- Study notes: `switch_to_osf_pal` is the key ABI boundary between the C bootloader and PAL firmware expectations.

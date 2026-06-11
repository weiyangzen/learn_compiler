# Research: sources/bpf-next/arch/m68k/fpsp040/skeleton.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/skeleton.S`
- Purpose: Linux/m68k integration layer for FPSP trap entry/exit, real exception fallbacks, user-memory access, and final return to the kernel’s generic exception path.
- Important symbols: trap entry stubs `ovfl`, `unfl`, `snan`, `operr`, `bsun`, `fline`, `unsupp`; real handlers `real_*`; `fpsp_done`, `fpsp_fmt_error`, `mem_write`, `mem_read`, `copyout`, `copyin`.
- Dependencies: Linux headers `<linux/linkage.h>`, `<asm/entry.h>`, `<asm/asm-offsets.h>`, kernel macros like `SAVE_ALL_INT`, `GET_CURRENT`, `ret_from_exception`, external FPSP frontends `fpsp_*`, and kernel handlers like `trap_c`.
- Integration role: this is the system-dependent glue the Motorola package expects downstream users to customize. In Linux it converts between FPSP-managed FPU state and the kernel trap model.
- Risks: mixes FPSP frame surgery with kernel exception machinery; bug-specific paths (`b1238_fix`, bug 1232 handling) are mask/version sensitive; supervisor/user copy helpers depend on `moves` fault fixups and exception tables.
- Study notes: unlike most files, this one is OS glue rather than math; comments explicitly distinguish “real” hardware exceptions from ones FPSP can fully absorb.

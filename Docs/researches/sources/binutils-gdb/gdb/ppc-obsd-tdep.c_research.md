# Research: sources/binutils-gdb/gdb/ppc-obsd-tdep.c

Source group: `group-000337-ad0454975c37`
Grouped report: `Docs/researches/groups/group-000337-ad0454975c37_research.md`

## `sources/binutils-gdb/gdb/ppc-obsd-tdep.c`
- Purpose: OpenBSD/PowerPC OSABI layer for core-note layout, regset conversion, long-double/return ABI policy, and sigtramp unwinding.
- Important symbols/config:
  - `ppcobsd_supply_gregset` / `ppcobsd_collect_gregset`: OpenBSD `.reg` note contains both GPR and FPR data in one block, so these wrap both generic PPC supply/collect paths.
  - `ppcobsd_gregset` / `ppcobsd_fpregset`, `ppcobsd_iterate_over_regset_sections`: expose `.reg` size `412`.
  - `ppcobsd_sigtramp_frame_sniffer`: identifies random-page sigtramp code by scanning page-aligned memory for `li r0,SYS_sigreturn; sc`.
  - `ppcobsd_sigtramp_frame_cache`: derives saved-register addresses from the first sigtramp instruction’s stack adjustment.
  - `ppcobsd_init_abi`: sets 64-bit `long double` as IEEE double, uses broken SysV return convention, installs SVR4 solib ops and sigtramp unwinder.
- Dependencies: generic frame/unwind utilities, integer extraction helpers, regset/regcache, `ppc-obsd-tdep.h`, SVR4 solib support.
- Integration role: OSABI-side decode/unwind logic for OpenBSD, complementing the native ptrace file.
- Risks:
  - Sigtramp detection is heuristic: fixed `4096` page size plus a small list of hardcoded offsets.
  - The fallback init block appears wrong: when initializing `ppcobsd_fpreg_offsets`, it writes into `ppcobsd_reg_offsets` fields instead. That is a visible maintenance/bug risk.
  - Core-note handling only emits `.reg`, reflecting OpenBSD’s packed layout assumptions.
- Study notes: this file is a good example of how GDB builds custom unwinders when symbol names are unreliable or randomized.

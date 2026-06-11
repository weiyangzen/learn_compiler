# Research: sources/binutils-gdb/gdb/ppc-netbsd-tdep.c

Source group: `group-000337-ad0454975c37`
Grouped report: `Docs/researches/groups/group-000337-ad0454975c37_research.md`

## `sources/binutils-gdb/gdb/ppc-netbsd-tdep.c`
- Purpose: NetBSD/PowerPC OSABI description for core-note layout, return-value rules, and signal trampoline unwinding.
- Important symbols/config:
  - `ppcnbsd_gregset` / `ppcnbsd_fpregset`: NetBSD regset descriptors using `ppcnbsd_reg_offsets`.
  - `ppcnbsd_iterate_over_regset_sections`: emits `.reg` and `.reg2` notes with fixed sizes `148` and `264`.
  - `ppcnbsd_return_value`: forces `ppc_sysv_abi_broken_return_value`; comment says NetBSD ABI behavior changed and is “broken”.
  - `ppcnbsd_sigtramp_cache_init`, `ppcnbsd_sigtramp`, `ppcnbsd2_sigtramp`: unwind two NetBSD sigtramp variants using stack offsets and saved register arrays.
  - `ppcnbsd_init_abi`: installs return convention, SVR4 solib ops, regset iterator, and signal unwinders.
- Dependencies: generic PPC ABI helpers, NetBSD OSABI glue, regcache/regset, tramp/trad frame unwinders, SVR4 solib support.
- Integration role: supplies the PPC-specific half of NetBSD support used by both core-file decoding and native target code.
- Risks:
  - Hardcoded trampoline instruction sequences and stack offsets are OS-version specific.
  - Return-value behavior is intentionally non-ideal and follows historical compiler/OS breakage.
  - `ppcnbsd_reg_offsets` is file-local `static`, while the header declares it `extern`; that interface mismatch is worth checking.
- Study notes: the OSABI layer is small; the most important content is the intentional ABI deviation and sigtramp layout knowledge.

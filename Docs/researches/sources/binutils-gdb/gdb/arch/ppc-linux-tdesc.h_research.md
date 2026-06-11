# Research: sources/binutils-gdb/gdb/arch/ppc-linux-tdesc.h

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arch/ppc-linux-tdesc.h`
- Purpose: declares the generated PPC/Linux `target_desc` objects shared across GDB, gdbserver, and IPA.
- Important symbols: the `extern const_target_desc_up tdesc_powerpc_*` declarations for 32/64-bit, Altivec, VSX, ISA 2.05/2.07, HTM, and e500 variants.
- Dependencies/integration: consumed by `ppc_linux_match_description` and any code that needs the canonical prebuilt tdescs.
- Risks/study notes: the names encode feature combinations, so consistency between these declarations and the selector logic is critical. Missing a declared/generated pair would fail at link time, not compile time.

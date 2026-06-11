# Research: sources/binutils-gdb/include/elf/sparc.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/sparc.h`
- Purpose: SPARC ELF ABI header defining `e_flags` extension/model bits, ordered section semantics, register symbol type, a large relocation table from classic SPARC through v9/TLS, and SPARC-specific object-attribute tags/hwcap bitmasks.
- Important symbols: `ELF64_R_TYPE_DATA/ID/INFO` are custom relocation-packing macros; `DT_SPARC_REGISTER` and the `ELF_SPARC_HWCAP*` / `HWCAP2*` bitfields expose loader-visible capability metadata.
- Risks/study notes: Conditional exclusion of some old reloc numbers via `SPARC64_OLD_RELOCS` means build configuration changes visible symbol tables. The hwcap commentary documents a Solaris/GNU divergence; consumers must not assume one-to-one equivalence with Solaris capability bits.

# Research: sources/binutils-gdb/elfcpp/powerpc.h

Source group: `group-000169-90ec7380e1b3`
Grouped report: `Docs/researches/groups/group-000169-90ec7380e1b3_research.md`

## `sources/binutils-gdb/elfcpp/powerpc.h`
- Purpose: PowerPC/PowerPC64-specific relocation, flag, attribute, and symbol-encoding definitions.
- Important symbols: shared `R_POWERPC_*` plus word-size-specific `R_PPC_*`/`R_PPC64_*`, `EF_PPC_*`, `EF_PPC64_ABI`, Power ABI object tags, `PPC*_OPT_*`, `STO_PPC64_LOCAL_*`, and helper functions `ppc64_decode_local_entry` / `ppc64_encode_local_entry`.
- Dependencies: pure header constants/helpers within `elfcpp`.
- Integration role: lets generic ELF readers decode PPC ABI details such as TOC handling, TLS relocations, ELFv2 local-entry metadata, and ABI-version bits in `e_flags`.
- Risks: many enum values intentionally alias between 32-bit and 64-bit forms, so consumers must interpret them in architecture context. The local-entry helpers are lightly documented and appear to operate on the encoded field value rather than raw `st_other`, which is easy to misuse.
- Study notes: this header captures the PPC64 ABI transition explicitly via `EF_PPC64_ABI` and local-entry encoding, so it is important for linker/call stub logic rather than just relocation lookup.

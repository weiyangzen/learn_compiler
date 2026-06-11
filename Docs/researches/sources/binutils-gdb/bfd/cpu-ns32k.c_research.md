# Research: sources/binutils-gdb/bfd/cpu-ns32k.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-ns32k.c`
Purpose: ns32k arch metadata plus displacement/immediate encoding helpers and relocation engines specialized for ns32k storage formats. Important symbols: `bfd_ns32k_arch`, `_bfd_ns32k_get_displacement`, `_bfd_ns32k_put_displacement`, `_bfd_ns32k_get_immediate`, `_bfd_ns32k_put_immediate`, `do_ns32k_reloc`, `_bfd_do_ns32k_reloc_contents`, `_bfd_ns32k_reloc_disp`, `_bfd_ns32k_reloc_imm`, and `_bfd_ns32k_final_link_relocate`. Dependencies/integration: includes `ns32k.h`; these helpers are backend-facing relocation primitives, not just metadata, and they encode ns32k-specific variable-width storage rules. Risks/study notes: this is one of the highest-risk files here because relocation math, overflow checking, COFF special cases, and custom bit encodings all coexist.

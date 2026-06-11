# Research: sources/binutils-gdb/bfd/elf-linker-x86.h

Source group: `group-000098-86be8b938d22`
Grouped report: `Docs/researches/groups/group-000098-86be8b938d22_research.md`

## `sources/binutils-gdb/bfd/elf-linker-x86.h`

Purpose: x86-specific option bridge between `ld` and BFD ELF backends. It defines structured linker parameters for CET, LAM, PLT generation, TLS ABI tagging, relocation reporting, and ISA-level reporting.

Important symbols/configuration:
- `enum elf_x86_prop_report`: bitmask-like control for warning/error reporting about missing IBT/SHSTK properties.
- `enum elf_x86_isa_level_report`: controls reporting of needed/used x86-64 ISA levels.
- `struct elf_linker_x86_params`: packed option set with many bitfields:
  - CET/LAM generation: `ibtplt`, `ibt`, `shstk`, `lam_u48`, `lam_u57`.
  - Link behavior: `no_reloc_overflow_check`, `static_before_all_inputs`, `has_dynamic_linker`, `report_relative_reloc`, `mark_plt`.
  - TLS ABI tagging knobs: `gnu2_tls_version_tag`, `gnu_tls_version_tag`.
  - ISA reporting/config: `isa_level`, `isa_level_report`.
  - Property report controls: `cet_report`, `lam_u48_report`, `lam_u57_report`.
  - Call padding config: `call_nop_as_suffix`, `call_nop_byte`.
- Exported API: `bfd_elf_linker_x86_set_options`.

Dependencies/integration:
- This header is a configuration contract, not implementation. Actual behavior lives in x86 backend code that consumes `bfd_link_info` plus these params.
- Fields directly correspond to ELF GNU property generation, PLT style, and ABI dependency tagging decisions.

Risks:
- Many options are interdependent but validation is not visible here; callers must set coherent combinations.
- Several fields encode tristate behavior numerically (`0/1/2`) rather than separate enums, so misuse is easy.
- The “report” enums are bitfields; combining severity and property-type flags correctly matters.

Study notes:
- This file is best treated as a stable frontend/backend ABI for x86 linker flags.
- The distinction between “generate property/tag” and “report missing property/tag” is explicit and separate.

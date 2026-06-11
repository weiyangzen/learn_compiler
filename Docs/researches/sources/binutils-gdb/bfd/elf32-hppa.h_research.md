# Research: sources/binutils-gdb/bfd/elf32-hppa.h

Source group: `group-000106-b38f3d432ddc`
Grouped report: `Docs/researches/groups/group-000106-b38f3d432ddc_research.md`

## `sources/binutils-gdb/bfd/elf32-hppa.h`
- Purpose: public interface header for the 32-bit HPPA ELF backend, exposing stub-management and GP/TLS-related entry points used by the linker side of BFD.
- Important symbols/configuration: declares `elf32_hppa_init_stub_bfd`, section-list/stub sizing/building APIs, `elf32_hppa_set_gp`, relocation-type helpers, and `bfd_elf32_hppa_gen_reloc_type`.
- Integration role: provides the bridge between generic linker orchestration and the HPPA-specific implementation in `elf32-hppa.c`.
- Dependencies: includes `elf-bfd.h`, `libhppa.h`, and `elf/hppa.h`, so it sits at the interface between generic ELF code and PA-RISC relocation encoding logic.
- Risks: declarations assume callers understand HPPA-specific relocation categories and stub workflow; the relocation-generator APIs are declared here but not explained in this file.
- Study notes: the `R_HPPA_*` macro aliases define the small “basic relocation” vocabulary expected from GAS, with BFD responsible for mapping those into full ELF/SOM-specific relocation forms later.

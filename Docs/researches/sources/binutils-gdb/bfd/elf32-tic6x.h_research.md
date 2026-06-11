# Research: sources/binutils-gdb/bfd/elf32-tic6x.h

Source group: `group-000119-bf5db9546ec2`
Grouped report: `Docs/researches/groups/group-000119-bf5db9546ec2_research.md`

## `sources/binutils-gdb/bfd/elf32-tic6x.h`
- Purpose: public header for the TI C6X 32-bit ELF backend, exposing assembler/linker-facing entry points and backend parameter structs.
- Important symbols/config:
  - `elf32_tic6x_merge_arch_attributes(int, int)` exposes ISA attribute merge policy.
  - `elf32_tic6x_set_use_rela_p(bfd *, bool)` lets the assembler/backend choose RELA vs REL generation per object.
  - `struct elf32_tic6x_params` carries `dsbt_index` and `dsbt_size` into linker backend state.
  - `elf32_tic6x_setup(...)` passes those params into the link hash table.
  - `elf32_tic6x_fix_exidx_coverage(...)` exposes unwind-table post-processing over ordered text sections.
- Dependencies/integration:
  - Depends on BFD types (`bfd`, `bfd_link_info`, `bfd_section`) and is consumed by assembler/linker code that needs to configure the backend.
- Risks:
  - Small API surface but highly stateful: callers must provide consistent DSBT parameters and relocation mode, or later link-time behavior in `elf32-tic6x.c` diverges.
- Study notes:
  - This header is the control-plane summary of the C6X backend: RELA selection, DSBT configuration, and EXIDX repair are the externally visible knobs.

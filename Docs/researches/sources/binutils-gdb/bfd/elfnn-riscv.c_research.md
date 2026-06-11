# Research: sources/binutils-gdb/bfd/elfnn-riscv.c

Source group: `group-000133-d7bd353441c9`
Grouped report: `Docs/researches/groups/group-000133-d7bd353441c9_research.md`

## `sources/binutils-gdb/bfd/elfnn-riscv.c`
Purpose: templated `NN`-bit RISC-V ELF backend for BFD. It owns most linker-time RISC-V policy: relocation classification/application, GOT/PLT/TLS/IFUNC allocation, relaxation, ELF attribute merging, GNU property handling, and core-note support. `ARCH_SIZE`/`elfNN-target.h` make the same body serve 32-bit and 64-bit backends.

Important symbols/configuration:
- Dynamic-reloc policy is macro-driven: `RISCV_NEED_DYNAMIC_RELOC`, `RISCV_GENERATE_DYNAMIC_RELOC`, `RISCV_COPY_INPUT_RELOC`, `RISCV_RESOLVED_LOCALLY`, `RISCV_TLS_GD_IE_NEED_DYN_RELOC`. These encode subtle PIC/PIE/shared/static/IFUNC/TLS rules.
- Backend state lives in `riscv_elf_link_hash_table` and `_bfd_riscv_elf_obj_tdata`; notable fields are local IFUNC hash state, PLT sizing/generators, `gnu_and_prop`, `plt_type`, TLS type tracking, and cached alignment data for relaxation.
- PLT generation is split between normal and `PLT_ZICFILP_UNLABELED` modes via `setup_plt_values`, with actual instruction emission in `riscv_make_plt_*`.
- Core link pipeline is visible in `riscv_elf_check_relocs` -> `riscv_elf_adjust_dynamic_symbol` -> `riscv_elf_late_size_sections` -> `riscv_elf_relocate_section` -> `riscv_elf_finish_dynamic_symbol` -> `riscv_elf_finish_dynamic_sections`.
- Relaxation is a major subsystem: `_bfd_riscv_relax_section` drives call/JAL/LUI/PCREL/TLS-LE/alignment rewrites, using delete relocs (`R_RISCV_DELETE`, `R_RISCV_DELETE_AND_RELAX`) and pc-relative bookkeeping (`riscv_pcrel_relocs`, `riscv_pcgp_relocs`).

Dependencies/integration:
- Deeply coupled to generic ELF/BFD internals: hash tables, section creation, dyn reloc lists, backend hooks, symbol callbacks, `elf_hash_table`, `elf_section_data`, `_bfd_elf_*`.
- Uses RISC-V ISA encoding helpers/macros from `elfxx-riscv.h`, `elf/riscv.h`, and `opcode/riscv.h` to synthesize and patch instructions.
- Integration is finalized through many `#define elf_backend_* ...` hook bindings before `#include "elfNN-target.h"`.

Risks:
- Very stateful multi-pass logic: relocation counting, local/global GOT refcounts, low-bit tagging of GOT offsets, and `last_iplt_index` make ordering bugs easy.
- Relaxation mutates relocs, contents, symbol values, and section sizes in place; cross-section `%pcrel_hi/%pcrel_lo` and delete-reloc handling are particularly fragile.
- Attribute merging uses file-scope mutable lists (`in_subsets`, `out_subsets`, `merged_subsets`), which is simple but not reentrant.
- Many policy decisions are hidden in macros, so behavior changes can be hard to reason about or test locally.

Study notes:
- Read this file by feature slice, not linearly: PLT/GOT/TLS/IFUNC first, then relocation application, then relaxation, then attributes/properties.
- For relocation debugging, focus on `perform_relocation`, `riscv_elf_relocate_section`, and the `%pcrel_*` record/resolve helpers.
- For loader-visible ABI behavior, inspect PLT/GOT emission, copy reloc handling, TLS GOT init, and GNU property driven PLT selection.

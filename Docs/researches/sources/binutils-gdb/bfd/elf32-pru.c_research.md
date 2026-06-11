# Research: sources/binutils-gdb/bfd/elf32-pru.c

Source group: `group-000114-545d6aca30bd`
Grouped report: `Docs/researches/groups/group-000114-545d6aca30bd_research.md`

## `sources/binutils-gdb/bfd/elf32-pru.c`
Purpose: Full BFD ELF backend for TI PRU, covering relocation decoding, final relocation application, linker relaxation, diff-reloc maintenance, and target registration.

Important symbols/configuration:
- Relocation metadata:
  - `elf_pru_howto_table_rel[]` defines PRU relocation semantics using `HOWTO`.
  - `lookup_howto()` lazily builds `elf_code_to_howto_index` for fast relocation-type lookup.
  - `pru_reloc_map[]` maps generic `BFD_RELOC_*` codes to PRU ELF reloc IDs.
- Special relocation handlers:
  - `pru_elf32_do_pmem_relocate`: masks PMEM addresses to `0x3fffff`, reflecting PRU program-memory addressing rules.
  - `pru_elf32_do_s10_pcrel_relocate`: custom handling for non-contiguous branch-offset fields via `GET_BROFF_SIGNED`/`SET_BROFF_URAW`.
  - `pru_elf32_do_u8_pcrel_relocate`: rejects LOOP targets `< 2`.
  - `pru_elf32_do_ldi32_relocate`: patches paired LDI instructions and detects old swapped-instruction object files.
- Main linker hook:
  - `pru_elf32_relocate_section()` handles REL and RELA, local/global symbol resolution, discarded-section handling, and per-reloc final application.
- Relaxation support:
  - `pru_elf_relax_delete_bytes()` shrinks code and updates reloc offsets, addends, diff-reloc contents, and symbol values/sizes.
  - `pru_elf32_relax_section()` collapses `R_PRU_LDI32` to `R_PRU_U16` when upper 16 bits are zero.
- Backend wiring:
  - permits both REL and RELA (`elf_backend_may_use_rel_p`, `elf_backend_may_use_rela_p`)
  - target name/symbol: `"elf32-pru"`, `pru_elf32_vec`

Dependencies:
- BFD/ELF internals: `_bfd_final_link_relocate`, `_bfd_elf_link_read_relocs`, `_bfd_elf_rela_local_sym`, `RELOC_FOR_GLOBAL_SYMBOL`, `RELOC_AGAINST_DISCARDED_SECTION`.
- PRU ISA helpers/macros from `elf/pru.h` and `opcode/pru.h`: instruction field extract/set, branch offset helpers, register selectors.
- Uses section-content caching in `elf_section_data(sec)->this_hdr.contents`.

Integration role:
- Converts PRU assembler/emitter relocations into final linked instruction/data encodings.
- Implements linker relaxation that changes both code bytes and relocation graph; this is important for code-size optimization and correctness of GNU diff relocs.
- Exposes all backend entry points expected by `elf32-target.h`.

Risks:
- Heavy dependence on instruction encoding macros; a mismatch with assembler/opcode definitions would silently corrupt code.
- Relaxation mutates section bytes, relocation offsets, local/global symbol tables, and addends together; this is correctness-sensitive.
- `SWAP_VALS` uses XOR-swap; safe here, but fragile style if aliases ever occur.
- Several paths assume invariant object formats and use `BFD_ASSERT`, so malformed or legacy objects can hard-fail.

Study notes:
- The most important flow is `lookup_howto` -> `pru_elf32_relocate_section` -> special `do_*_relocate` helpers.
- Diff-reloc maintenance is a notable backend-specific detail: shrinking code requires updating already-materialized difference values in section contents, not just reloc metadata.
- The `R_PRU_LDI32` relaxation path is the key optimization feature in this file.

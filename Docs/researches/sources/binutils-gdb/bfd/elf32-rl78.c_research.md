# Research: sources/binutils-gdb/bfd/elf32-rl78.c

Source group: `group-000114-545d6aca30bd`
Grouped report: `Docs/researches/groups/group-000114-545d6aca30bd_research.md`

## `sources/binutils-gdb/bfd/elf32-rl78.c`
Purpose: RL78 ELF backend implementing relocation lookup, complex expression reloc evaluation, PLT-like thunking for 16-bit code references, ABI flag merging, and extensive linker relaxation.

Important symbols/configuration:
- Relocation tables/macros:
  - `RL78REL` and `RL78_OP_REL` build `rl78_elf_howto_table[]`.
  - Table includes standard direct relocs, internal relax markers (`R_RL78_RH_RELAX`, `R_RL78_RH_SFR`, `R_RL78_RH_SADDR`), and stack-based expression relocs (`R_RL78_SYM`, `R_RL78_OP*`, `R_RL78_ABS*`).
  - `rl78_reloc_map[]` maps generic BFD relocs to RL78-specific ones.
- Complex reloc evaluator:
  - `rl78_stack[]` and `rl78_stack_top` implement a tiny VM stack.
  - `rl78_compute_complex_reloc()` interprets symbolic/math operators, section-size/top operators, ROM/RAM-top operators, and terminal ABS/PCREL encodings.
  - `check_overflow()` applies overflow policy from `howto`.
- Relocation application:
  - `rl78_special_reloc()` handles assembler-time complex reloc sequences in non-linker contexts.
  - `rl78_elf_relocate_section()` is the final-link path; it resolves symbols, synthesizes low-memory PLT thunks for `R_RL78_DIR16S` if target code is outside RL78 16-bit reachable space, and writes relocation results.
- ABI/object flags:
  - `_start` and `__datastart` are used by `get_romstart()`/`get_ramstart()`.
  - `rl78_elf_merge_private_bfd_data()` checks CPU-class flags and 64-bit-double compatibility.
  - `bfd_elf32_rl78_set_target_flags()` controls `no_warn_mismatch`.
- Relaxation and thunking:
  - `rl78_elf_check_relocs()` reserves `.plt` entries for long function references.
  - `rl78_elf_early_size_sections()` allocates `.plt` contents.
  - `rl78_elf_finish_dynamic_sections()` sanity-checks filled PLT entries.
  - `rl78_elf_relax_plt_section()` removes unnecessary thunks once symbol placement becomes known.
  - `rl78_elf_relax_section()` performs instruction shrinking, branch shortening, addr16-to-saddr/sfr rewrites, and alignment-gap reduction.
  - `elf32_rl78_relax_delete_bytes()` updates section contents, relocs, symbols, and sizes after deletions.

Dependencies:
- Core BFD/ELF linker machinery and many helper macros from `elf/rl78.h`.
- Uses synthetic linker-created `.plt` section despite this not being ELF dynamic linking in the usual sense; it is really a low-memory thunk area.

Integration role:
- Bridges RL78 ISA/addressing constraints into the generic ELF linker.
- Important dual role:
  - relocation semantics, including expression-evaluation relocs emitted by gas
  - code-size/correctness relaxation driven by special `RH_RELAX` markers
- The `.plt` support is architecture-specific thunking for 16-bit function references, not standard shared-library PLT machinery.

Risks:
- Global static caches in `get_romstart()`/`get_ramstart()` and global expression stack state mean backend code is not reentrant and assumes serialized linker usage.
- Relaxation is invasive: deleting bytes requires synchronized updates to reloc offsets, symbol values/sizes, and alignment markers.
- CPU-flag merge logic has architecture-specific policy branches; mixing “ANY_CPU”, G10, and G13/G14 objects can fail in non-obvious ways.
- The complex-reloc VM can report divide-by-zero and stack overflow/underflow only at link time.

Study notes:
- The two central ideas are:
  - stack-machine expression relocs
  - linker relaxation driven by `R_RL78_RH_RELAX` markers
- `valid_16bit_address()` explains why `.plt` thunks exist: RL78 needs low-memory stubs for 16-bit references to higher code addresses.
- `relax_addr16[]` is a compact opcode rewrite table worth studying alongside the relax loop.

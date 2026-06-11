## `sources/binutils-gdb/bfd/elf32-ft32.c`
- Purpose: FT32-specific 32-bit ELF BFD backend. It defines relocation semantics, final-link relocation behavior, and linker relaxation that fuses adjacent FT32 instructions into shorter encodings.
- Important symbols/configuration: `ft32_elf_howto_table` is the core relocation descriptor table; `ft32_reloc_map` maps generic BFD reloc codes to FT32 ELF reloc IDs; backend hooks are wired via `elf_backend_relocate_section`, `bfd_elf32_bfd_relax_section`, and target macros at the end.
- Relocation handling: `ft32_info_to_howto_rela` validates `R_FT32_*` values; `ft32_elf_relocate_section` resolves local/global symbols with standard BFD helpers, then special-cases `R_FT32_SC0`, `R_FT32_SC1`, and `R_FT32_DIFF32` while delegating most work to `_bfd_final_link_relocate`.
- Relaxation flow: `ft32_reloc_shortable` decides whether relocations can become shortcodes; `ft32_elf_relax_section` scans adjacent relocs, fuses them into one 27-bit packed instruction, rewrites reloc kinds to `R_FT32_SC0`/`SC1` or `NONE`, and removes bytes with `elf32_ft32_relax_delete_bytes`.
- Dependencies/integration: relies on generic ELF/BFD machinery plus FT32-specific opcode helpers from `elf/ft32.h` and `opcode/ft32.h` (`ft32_split_shortcode`, `ft32_merge_shortcode`, `ft32_shortcode`).
- Risks: relaxation is intricate and mutates section contents, relocs, local symbols, and global symbols in place; diff reloc maintenance (`R_FT32_DIFF32`) is easy to get wrong when code shrinks; `error_return` in `ft32_elf_relax_section` still returns `true`, which looks like failure masking; one `irel_next->r_info` rewrite uses the first reloc’s symbol field, which is worth auditing.
- Study notes: trace `R_FT32_18` through relaxation, because it is the only reloc converted into `SC0`/`SC1`; the addend-fixup helpers show how this backend preserves reloc semantics after instruction deletion.

## `sources/binutils-gdb/bfd/elf32-gen.c`
- Purpose: generic fallback 32-bit ELF backend for unknown machines. It is explicitly minimal and intended mainly for readers like GDB/objdump, not real relocation/link support.
- Important symbols/configuration: a single `dummy` `reloc_howto_type` named `"UNKNOWN"` is returned by both `elf_generic_info_to_howto` and `elf_generic_info_to_howto_rel`.
- Integration role: `elf32_generic_link_add_symbols` rejects any input section carrying `SEC_RELOC`; otherwise it delegates to `bfd_elf_link_add_symbols`. Target variants are emitted as `"elf32-little"` and `"elf32-big"` with `EM_NONE`.
- Dependencies: uses only generic BFD/ELF helpers and `bfd_map_over_sections`.
- Risks: any actual relocation-bearing ELF of unknown machine type is treated as wrong format; there is no architecture-specific relocation interpretation, so this backend is intentionally unsuitable for full linking.
- Study notes: this file is a good baseline for what `elf32-target.h` needs from a backend when almost all target behavior is omitted.

## `sources/binutils-gdb/bfd/elf32-h8300.c`
- Purpose: Renesas H8/300 ELF backend implementing relocation lookup, final relocation application, object-machine flag encoding/decoding, and aggressive instruction relaxation.
- Important symbols/configuration: `h8_elf_howto_table` defines H8 relocation formats; `h8_reloc_map` maps BFD reloc codes; `elf32_h8_mach`, `elf32_h8_object_p`, and `elf32_h8_final_write_processing` translate between ELF `e_flags` and BFD machine variants.
- Relocation path: `elf32_h8_relocate_section` resolves symbols and calls `elf32_h8_final_link_relocate`, which performs concrete writes for absolute, pc-relative, 24-bit packed, and special H8 relocation forms. `special` preserves reloc addresses for `-r` links instead of fully resolving pcrel cases.
- Relaxation role: `elf32_h8_relax_section` recognizes many opcode-specific shrink opportunities called out in the comment block, rewrites opcodes/reloc kinds, and removes bytes via `elf32_h8_relax_delete_bytes`; `elf32_h8_get_relocated_section_contents` exists so relaxed cached contents can still be relocated correctly later.
- Dependencies/integration: depends on `elf/h8.h`, `cpu-h8300.h`, and generic ELF link macros. Two target variants are emitted by re-including `elf32-target.h`: `elf32-h8300` and `elf32-h8300-linux`.
- Risks: relaxation contains many opcode pattern checks followed by `abort()` on unexpected encodings; static `last_input_section`/`last_reloc` adds statefulness across calls; `elf32_h8_info_to_howto_rel` always returns `false`, so REL-form input is effectively unsupported here.
- Study notes: the long comment describing relaxation opportunities matches the implementation structure closely; follow `R_H8_DIR24R8`, `R_H8_PCREL16`, `R_H8_DIR16A8`, `R_H8_DIR24A8`, `R_H8_DIR32A16`, and `R_H8_DISP32A16` to understand the backend’s code-size optimization strategy.

## `sources/binutils-gdb/bfd/elf32-hppa.c`
- Purpose: full PA-RISC 32-bit ELF backend handling relocations, GOT/PLT/TLS, dynamic linking, linker-generated stubs, symbol visibility rules, copy-reloc policy, core-note parsing, and final-link instruction patching.
- Important symbols/configuration: `elf32_hppa_link_hash_table` extends the ELF link hash with stub tables, segment bases, TLS bookkeeping, and stub grouping state; `elf32_hppa_stub_hash_entry` records per-stub placement and target data; constants like `PLT_ENTRY_SIZE`, `GOT_ENTRY_SIZE`, and stub sizes define ABI-visible layout. Three target variants are produced at the bottom: HP-UX, GNU/Linux, and NetBSD.
- Stub/linker integration: `elf32_hppa_setup_section_lists`, `elf32_hppa_next_input_section`, `group_sections`, `get_local_syms`, `elf32_hppa_size_stubs`, and `elf32_hppa_build_stubs` implement long-branch/import/export stub discovery, grouping, sizing, and emission. `hppa_type_of_stub` decides whether a call needs a stub based on PLT state and branch reach.
- Dynamic linking/TLS: `elf32_hppa_check_relocs`, `allocate_plt_static`, `allocate_dynrelocs`, `elf32_hppa_late_size_sections`, `elf32_hppa_finish_dynamic_symbol`, and `elf32_hppa_finish_dynamic_sections` collectively size and fill `.plt`, `.got`, `.rela.*`, copy relocs, and TLS GOT entries. TLS support distinguishes `GOT_NORMAL`, `GOT_TLS_GD`, `GOT_TLS_LDM`, and `GOT_TLS_IE`.
- Final relocation path: `final_link_relocate` performs the PA-RISC instruction-field math using `libhppa` helpers, including branch range checks, GP-relative conversions, stub redirection, and segment-relative/TLS transforms; `elf32_hppa_relocate_section` wraps that with symbol resolution plus GOT/PLT/TLS relocation emission.
- Dependencies: tightly coupled to `elf/hppa.h`, `libhppa.h`, local declarations in `elf32-hppa.h`, and shared HPPA helpers in `elf-hppa.h`. It also relies heavily on generic ELF callback hooks and linker hash-table traversal.
- Risks: this is state-heavy and ABI-sensitive code with many implicit invariants, low-bit tagging of GOT/PLT offsets as initialization flags, and multiple `abort()` sites on unexpected encodings/state; stub grouping heuristics directly affect reachability; `RELATIVE_DYNRELOCS` is disabled here, so all supported copied dynamic relocs are treated as absolute.
- Study notes: read in lifecycle order: `check_relocs` -> size/allocate dynamic sections -> size/build stubs -> `relocate_section`/`final_link_relocate` -> finish dynamic sections. The file’s opening commentary about stub types is essential context for the middle third of the implementation.

## `sources/binutils-gdb/bfd/elf32-hppa.h`
- Purpose: public interface header for the 32-bit HPPA ELF backend, exposing stub-management and GP/TLS-related entry points used by the linker side of BFD.
- Important symbols/configuration: declares `elf32_hppa_init_stub_bfd`, section-list/stub sizing/building APIs, `elf32_hppa_set_gp`, relocation-type helpers, and `bfd_elf32_hppa_gen_reloc_type`.
- Integration role: provides the bridge between generic linker orchestration and the HPPA-specific implementation in `elf32-hppa.c`.
- Dependencies: includes `elf-bfd.h`, `libhppa.h`, and `elf/hppa.h`, so it sits at the interface between generic ELF code and PA-RISC relocation encoding logic.
- Risks: declarations assume callers understand HPPA-specific relocation categories and stub workflow; the relocation-generator APIs are declared here but not explained in this file.
- Study notes: the `R_HPPA_*` macro aliases define the small “basic relocation” vocabulary expected from GAS, with BFD responsible for mapping those into full ELF/SOM-specific relocation forms later.

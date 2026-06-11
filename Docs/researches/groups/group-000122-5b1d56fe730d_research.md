## `sources/binutils-gdb/bfd/elf32-z80.c`
- Purpose: Z80/eZ80-specific 32-bit ELF backend for BFD. It defines relocation semantics, final relocation application, machine-flag encoding, and target registration for `elf32-z80`.
- Important symbols/configuration: `elf_z80_howto_table` is the core ABI table, covering 8/16/24/32-bit absolute relocs, PC-relative 8-bit relocs, byte/word extract relocs, and custom `R_Z80_16_BE`. Lookup flows are `z80_reloc_type_lookup`, `z80_reloc_name_lookup`, `z80_rtype_to_howto`, and `z80_info_to_howto_rela`. `OCTETS_PER_BYTE` is hard-coded to `1`.
- Dependencies: relies on generic ELF/BFD helpers (`bfd_elf_generic_reloc`, `_bfd_final_link_relocate`, `_bfd_elf_rela_local_sym`, `RELOC_FOR_GLOBAL_SYMBOL`, `RELOC_AGAINST_DISCARDED_SECTION`) plus Z80 ELF constants from `elf/z80.h`.
- Integration role: `z80_elf_relocate_section` is the final-link relocation loop; `z80_elf_final_write_processing` maps BFD machine variants to `EF_Z80_MACH_*` and stamps `EM_Z80`; `z80_elf_object_p` reverses that on input; `z80_is_local_label_name` extends local-label detection to `.L*`.
- Risks: unsupported reloc names/types in the lookup helpers print directly with `printf`, which is unusual for BFD error paths; `z80_elf_relocate_section` does not inspect the return value of `z80_elf_final_link_relocate`; machine mismatches fall back after error reporting, so some failures degrade into default behavior.
- Study notes: this backend is RELA-oriented, with `elf_info_to_howto` and `elf_info_to_howto_rel` both bound to the RELA handler. `R_Z80_16_BE` is the only relocation with custom byte-writing logic.

## `sources/binutils-gdb/bfd/elf32.c`
- Purpose: thin instantiation unit for generic 32-bit ELF support.
- Important symbols/configuration: only `#define ARCH_SIZE 32`, then it includes `elfcode.h`, which supplies the shared implementation via macro expansion.
- Dependencies: entirely depends on `elfcode.h`’s macro-driven template model.
- Integration role: this is the generic 32-bit ELF backend body, reused across targets that do not need per-architecture overrides here.
- Risks: almost all behavior is hidden in the include, so changes depend on the macro contract rather than local code; this file itself provides no target-specific validation or relocation policy.
- Study notes: treat it as a template instantiation point, not a standalone implementation.

## `sources/binutils-gdb/bfd/elf64-alpha.c`
- Purpose: full Alpha 64-bit ELF backend, including relocations, GOT/PLT management, TLS handling, linker relaxation, ECOFF `.mdebug` interop, and a FreeBSD-flavored variant.
- Important symbols/configuration: large relocation ABI table `elf64_alpha_howto_table`; BFD-to-ELF relocation map `elf64_alpha_reloc_map`; Alpha-specific linker/object state in `alpha_elf_got_entry`, `alpha_elf_reloc_entry`, `alpha_elf_link_hash_entry`, `alpha_elf_link_hash_table`, and `alpha_elf_obj_tdata`. `elf64_alpha_use_secureplt` globally selects old vs secure PLT layouts.
- Dependencies: heavy use of generic ELF linker infrastructure plus Alpha ABI constants from `elf/alpha.h`; also depends on ECOFF swap/debug code (`ecoff-bfd.h`, `libecoff.h`, `ecoffswap.h`) to support `.mdebug`.
- Integration role: `elf64_alpha_check_relocs`, GOT/PLT sizing helpers, `elf64_alpha_relax_section`, and `elf64_alpha_relocate_section` implement the linker pipeline. `elf64_alpha_final_link` additionally merges ECOFF debug data and writes non-dynobj GOT subsegments. The tail of the file re-instantiates the target for FreeBSD by overriding OSABI header init.
- Risks: stateful GOT merging and `use_count`/`reloc_done` bookkeeping are intricate and easy to break; many paths rely on `BFD_ASSERT` or `abort()` for invariants; several policies are section-name hacks (`.mdebug`, `.sdata`, `.sbss`, `.lit4`, `.lit8`); relaxation is multi-pass and mutates both instructions and relocation streams, so ordering assumptions are critical.
- Study notes: key Alpha-specific themes are multi-subsection GOTs, PLT entries keyed off surviving `R_ALPHA_LITERAL` uses, and aggressive relaxation of literal/TLS call sequences. Debug support is unusual because it preserves and re-emits ECOFF metadata inside ELF.

## `sources/binutils-gdb/bfd/elf64-amdgcn.c`
- Purpose: minimal AMDGCN ELF backend that mainly identifies valid AMDGPU ELF objects and binds them to the AMDGCN architecture.
- Important symbols/configuration: `elf64_amdgcn_object_p` checks `EM_AMDGPU`, rejects deprecated HSA ABI objects with `EI_ABIVERSION < ELFABIVERSION_AMDGPU_HSA_V3`, extracts the GPU model from `EF_AMDGPU_MACH`, and rejects non-GCN AMDGPU variants below `EF_AMDGPU_MACH_AMDGCN_MIN`.
- Dependencies: uses AMDGPU ELF constants from `elf/amdgpu.h` and the generic `elf64-target.h` target template.
- Integration role: this backend is mostly a format discriminator/registrar for `elf64-amdgcn`; relocation handling is delegated to default “no special reloc” paths.
- Risks: old HSA-v2 objects are explicitly unsupported; the code assumes machine selection comes from `e_flags`, so alternate encodings are intentionally rejected.
- Study notes: this file is much closer to a target declaration than a linker backend; the meaningful logic is almost entirely in `object_p`.

## `sources/binutils-gdb/bfd/elf64-bpf.c`
- Purpose: 64-bit ELF backend for Linux eBPF, with relocation decoding/application for BPF instruction formats and both little- and big-endian target registrations.
- Important symbols/configuration: relocation enum and `bpf_elf_howto_table` are generated from `bpf-reloc.def`; lookup flows are `bpf_index_for_rtype`, `bpf_reloc_type_lookup`, `bpf_reloc_name_lookup`, and `bpf_info_to_howto`. `bpf_elf_relocate_section` handles the important runtime cases: branch/call-style `R_BPF_64_32`, absolute `ABS32/ABS64/NODYLD32`, and split-immediate `R_BPF_64_64` for `lddw`.
- Dependencies: uses `elf/bpf.h`, `libiberty.h`, the shared ELF linker macros, and generated relocation definitions from `bpf-reloc.def`.
- Integration role: `bpf_elf_generic_reloc` is the assembler/install-time relocation helper; it exists because BPF instruction encoding needs custom field placement, especially the 128-bit `lddw` immediate layout. The file also sets REL-only backend policy (`may_use_rel_p = 1`, default RELA disabled).
- Risks: `bpf_index_for_rtype` treats unknown relocation types as unreachable and asserts; relocation code continues after diagnostics via callbacks rather than hard-failing immediately; instruction-field extraction/writing is highly format-specific, so bitfield mistakes would corrupt bytecode.
- Study notes: the backend distinguishes ELF target endianness names (`elf64-bpfle`/`elf64-bpfbe`), but relocation installation is intentionally custom rather than generic BFD logic. PC-relative BPF relocation is expressed in 64-bit instruction words, not bytes.

## `sources/binutils-gdb/bfd/elf64-gen.c`
- Purpose: generic fallback 64-bit ELF backend for reading/inspecting ELF files without architecture-specific relocation support.
- Important symbols/configuration: a single dummy `reloc_howto_type` named `"UNKNOWN"`; both `elf_generic_info_to_howto` and `elf_generic_info_to_howto_rel` assign that dummy howto.
- Dependencies: generic ELF/BFD support only; target instantiation is via `elf64-target.h`.
- Integration role: `elf64_generic_link_add_symbols` rejects inputs that actually contain relocations by scanning sections with `check_for_relocs`; otherwise it defers to normal `bfd_elf_link_add_symbols`. Target names are `elf64-little` and `elf64-big` with `bfd_arch_unknown` / `EM_NONE`.
- Risks: usable for GDB/objdump-style structural reading, but not for linking real relocatable ELF content; all relocation semantics are intentionally absent.
- Study notes: this is the “best-effort reader” backend. The explicit relocation rejection is the key guardrail that prevents generic ELF from pretending to support real relocation processing.

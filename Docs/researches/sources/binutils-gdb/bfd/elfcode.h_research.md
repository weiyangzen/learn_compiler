# Research: sources/binutils-gdb/bfd/elfcode.h

Source group: `group-000127-e6a72c03224f`
Grouped report: `Docs/researches/groups/group-000127-e6a72c03224f_research.md`

## `sources/binutils-gdb/bfd/elfcode.h`
- Purpose: size-parameterized generic ELF reader/writer for BFD, compiled once for 32-bit and once for 64-bit. It implements ELF header/program header/section header/symbol/relocation/dynamic entry swapping, object-file probing, symbol and relocation slurping, output writing, checksum generation, and in-memory reconstruction.
- Important symbols/configuration: the `NAME(...)` macro family renames exported functions per width; `ELF_R_INFO/ELF_R_SYM/ELF_R_TYPE`, `ELFCLASS`, `FILE_ALIGN`, `H_GET_WORD/H_PUT_WORD`, and friends switch behavior on `ARCH_SIZE`. `NAME(_bfd_elf,size_info)` publishes the backend vtable-sized operations structure.
- Input path: `elf_object_p` is the central probe/loader. It validates ELF identity/class/endianness/machine, allocates ELF tdata, reads section/program headers, handles overflow encodings like `SHN_XINDEX` and `PN_XNUM`, reconstructs dynamic symbols when section headers are absent, creates BFD sections, and calls backend hooks such as `elf_backend_object_p`.
- Serialization path: `elf_write_relocs`, `elf_write_out_phdrs`, and `elf_write_shdrs_and_ehdr` emit relocations and headers. `elf_write_relocs` converts BFD relocations back into ELF `REL`/`RELA`, simplifies some absolute-zero symbol references to `STN_UNDEF`, and validates cross-target reloc compatibility.
- Symbol/reloc decoding: `elf_slurp_symbol_table` converts raw ELF symbols into `elf_symbol_type`/`asymbol`, applying section mapping, value rebasing for ET_EXEC/ET_DYN, binding/type flags, version info, and backend symbol-processing hooks. `elf_slurp_reloc_table` and `elf_slurp_reloc_table_from_section` decode relocation sections into BFD `arelent` arrays and use backend `info_to_howto` callbacks for relocation semantics.
- Extra tooling role: `NAME(_bfd_elf,bfd_from_remote_memory)` reconstructs an ELF image from PT_LOAD segments in remote memory, which is useful for debuggers/core-style consumers when only memory contents are available.
- Dependencies: tightly coupled to BFD core (`bfd.h`, `bfdlink.h`, `libbfd.h`), ELF-specific support (`elf-bfd.h`, `elfcore.h`), and per-target backend callbacks via `get_elf_backend_data(abfd)`.
- Risks/study notes: this file is intentionally permissive in some corruption cases, sometimes downgrading to warnings and `read_only` mode instead of hard failure. The most useful study path is `elf_object_p` for ingestion, then `elf_slurp_symbol_table`/`elf_slurp_reloc_table`, then the output side, while keeping in mind that target-specific files like `elf64-x86-64.c` supply the relocation meaning and backend hooks.

# Research: sources/binutils-gdb/bfd/elfcore.h

Source group: `group-000128-1591a2c9dc51`
Grouped report: `Docs/researches/groups/group-000128-1591a2c9dc51_research.md`

## `sources/binutils-gdb/bfd/elfcore.h`

Purpose: ELF core-file support inside BFD. This code recognizes ELF core dumps, exposes a few core metadata accessors, validates/program-header-parses core files, and can scan an embedded ELF image inside a core segment to recover a `build-id`.

Important symbols/configuration:
- `elf_core_file_failing_command`, `elf_core_file_failing_signal`, `elf_core_file_pid`: thin accessors into `elf_tdata(abfd)->core`.
- `elf_core_file_matches_executable_p(core_bfd, exec_bfd)`: matching policy is `xvec` equality first, then exact `build_id` match if both exist, otherwise basename comparison against `core->program`.
- `elf_core_file_p(abfd)`: main core-format probe/parser.
  - Validates ELF magic, `EI_CLASS == ELFCLASS`, endianness, `e_machine`, optional exact OSABI, `ET_CORE`, and program-header sizing.
  - Handles extended program-header count via `PN_XNUM` and `sh_info` from section header 0.
  - Allocates/stores `elf_tdata(abfd)->phdr`, swaps external phdrs to internal form, sets arch via `bfd_default_set_arch_mach`, invokes backend override hook `elf_backend_object_p`, and creates BFD sections from phdrs via `bfd_section_from_phdr`.
  - Detects truncated segments against `bfd_get_file_size` and marks `abfd->read_only = 1` after warning.
  - Saves `abfd->start_address` from ELF entry.
- `NAME(_bfd_elf, core_find_build_id)(abfd, offset)`: seeks to a PT_LOAD-contained ELF image, validates it as ELF, reads its phdrs, scans `PT_NOTE` segments via `_bfd_elf_read_notes`, and returns true once `abfd->build_id` is populated.
- Compile/config knobs visible here: `ELFCLASS`, `DEBUG`, `EI_*`, `ELFDATA*`, `ET_CORE`, `PN_XNUM`, `PT_NOTE`, `EM_NONE`.

Dependencies:
- Strong coupling to BFD ELF internals: `bfd`, `elf_tdata`, `elf_elfheader`, `bfd_alloc`, `bfd_read`, `bfd_seek`, `bfd_set_error`, `_bfd_error_handler`.
- Uses ELF swap/validation helpers: `elf_file_p`, `elf_swap_ehdr_in`, `elf_swap_phdr_in`, `elf_swap_shdr_in`.
- Relies on backend descriptor/hook surface: `get_elf_backend_data`, machine/OSABI fields, `elf_backend_object_p`.
- Uses C library string/memory routines: `memcmp`, `strcmp`, `strrchr`.

Integration role:
- This is core-format ingestion logic on the BFD side, bridging raw ELF core/program headers into normal BFD sections like the comment-described `.reg` / `.reg2` access path.
- The executable matching helper is a key handoff point for debugger/corefile workflows: prefer build-id, fallback to executable basename.
- `core_find_build_id` supports extracting identity from an ELF image nested inside a core segment rather than from the outer core itself.

Risks:
- `elf_core_file_matches_executable_p` sets `bfd_error_system_call` on `xvec` mismatch, which is semantically surprising for a format/target mismatch path.
- Filename fallback only compares basename; multiple different executables with the same leaf name can match if build-ids are absent.
- `elf_core_file_p` mixes `wrong` and `fail` exits carefully, but callers must distinguish `bfd_error_wrong_format` from generic I/O/allocation failure.
- The truncation check only warns and sets read-only; downstream readers must tolerate partially invalid segment contents.
- `core_find_build_id` increments the `i_phdr` pointer through the loop, so the original base pointer is not retained in local scope; safe here, but easy to misuse if later extended.

Study notes:
- Read `elf_core_file_p` as a staged validator: external header read -> byte/class/machine checks -> phdr count recovery -> phdr allocation/swap -> backend hooks -> phdr-to-section materialization.
- The file demonstrates BFD’s common “external struct on disk, swap into internal struct” pattern.
- Matching policy order matters: target vector, then build-id, then filename. That is the practical identity model exposed by this code.
- `NAME(_bfd_elf, core_find_build_id)` is macro-generated naming, so final symbol name depends on surrounding BFD ELF backend macro setup.

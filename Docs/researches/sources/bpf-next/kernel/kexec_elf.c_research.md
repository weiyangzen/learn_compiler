# Research: sources/bpf-next/kernel/kexec_elf.c

Source group: `group-003918-0971a66dd1ff`
Grouped report: `Docs/researches/groups/group-003918-0971a66dd1ff_research.md`

## `sources/bpf-next/kernel/kexec_elf.c`
Purpose: ELF parser/validator used by `kexec_file_load` loaders to inspect an in-memory kernel image buffer and translate PT_LOAD program headers into kexec buffer placements.

Important symbols/configuration:
- Endianness/class conversion helpers: `elf{16,32,64}_to_cpu()`.
- Validation: `elf_read_ehdr()`, `elf_is_ehdr_sane()`, `elf_read_phdr()`, `elf_is_phdr_sane()`, `kexec_build_elf_info()`.
- Public entry points: `kexec_elf_probe()` and `kexec_elf_load()`.

Dependencies:
- Depends on `struct kexec_elf_info`, `struct kexec_buf`, `kexec_add_buffer()`, and arch `elf_check_arch()`.
- Uses kernel ELF structs only; no filesystem interaction here.

Integration role:
- Sits between a raw kernel image buffer and generic kexec segment placement.
- Converts ELF PT_LOAD segments into `kexec_add_buffer()` calls, preserving alignment, physical-address hints, and load order.

Risks:
- Only PT_LOAD segments are loaded; PT_INTERP explicitly rejects ordinary user executables.
- `lowest_load_addr` remains `ULONG_MAX` if there are no PT_LOAD segments; callers must already guarantee a valid executable image.
- Sanity checks focus on table bounds and overflow, not semantic validation beyond executable type/interpreter rejection.

Study notes:
- The parser supports cross-endian ELF by normalizing fields before use.
- `kexec_elf_probe()` is intentionally lightweight: validate, free, then ask `elf_check_arch()`.

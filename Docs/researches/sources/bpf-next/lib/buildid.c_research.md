# Research: sources/bpf-next/lib/buildid.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/buildid.c`
- Purpose: parse ELF build IDs from files, VMAs, or raw note buffers with faultable and nofault reader modes.
- Important symbols: `struct freader` helpers (`freader_init_*`, `freader_fetch`, `freader_cleanup`), `parse_build_id()`, ELF-class-specific parsers `get_build_id_32/64()`, public APIs `build_id_parse_nofault`, `build_id_parse`, `build_id_parse_file`, `build_id_parse_buf`, and `init_vmlinux_build_id()`.
- Dependencies/config: uses folio/page-cache APIs, `__kernel_read`, ELF headers, `secretmem_mapping`, and optional `CONFIG_STACKTRACE_BUILD_ID` / `CONFIG_VMCORE_INFO`.
- Integration role: shared utility for symbolization, stack traces, vmcore metadata, and file-backed build-id consumers without duplicating ELF note parsing.
- Risks: only scans `PT_NOTE` program headers, capped at `MAX_PHDR_CNT`; nofault mode fails if pages are not cached; pointer returned by `freader_fetch()` is invalidated by later fetches.
- Study notes: `freader` abstracts both contiguous-memory and file-backed access; note parsing is shared across ELF32/ELF64 because `Elf32_Nhdr`/`Elf64_Nhdr` layout matches.

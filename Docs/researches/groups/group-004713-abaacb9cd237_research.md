## `sources/elfutils/libdwfl/elf-from-memory.c`
- Purpose: rebuild an `Elf *` from a remote process/core memory image by reading the ELF header and `PT_LOAD` segments via a caller-supplied `read_memory` callback.
- Important symbols/config: `elf_from_remote_memory`, `read_memory`, `loadbasep`, `pagesize`, `Elf32_Ehdr`/`Elf64_Ehdr`, `elf32_xlatetom`/`elf64_xlatetom`, `elf_memory`, `ELF_F_MALLOCED`.
- Dependencies: libelf translation APIs, `libdwflP.h` error reporting (`__libdwfl_seterrno`), remote-memory access supplied by callers such as proc-memory readers.
- Integration role: used when there is no file path or the mapped file is stale/deleted; reconstructs enough of the on-memory file to let libdwfl/libelf operate on it as a normal ELF.
- Risks/study notes: segment alignment check assumes `pagesize` behaves like a power-of-two page mask; `segments_end`/`segments_end_mem` track the last `PT_LOAD` seen, so correctness relies on phdr ordering by file offset; section headers are deliberately zeroed if not present in memory, which trades completeness for a valid in-memory ELF.

## `sources/elfutils/libdwfl/find-debuginfo.c`
- Purpose: implement the standard `find_debuginfo` callback, first by build-id and then by debug-path / `.gnu_debuglink` style lookup.
- Important symbols/config: `dwfl_standard_find_debuginfo`, `find_debuginfo_in_path`, `try_open`, `validate`, `check_crc`, `DEFAULT_DEBUGINFO_PATH`, `ENABLE_LIBDEBUGINFOD`.
- Dependencies: `Dwfl_Module` state from `libdwflP.h`, CRC helpers (`__libdwfl_crc32_file`), build-id helpers (`__libdwfl_find_build_id`, `dwfl_build_id_find_debuginfo`), optional debuginfod client.
- Integration role: central policy layer for locating separate debuginfo and alt debug files; updates `mod->debug.elf` / `mod->alt_elf` early when validation needs an opened ELF.
- Risks/study notes: path semantics are subtle (`+`/`-` prefixes control CRC checking globally and per-element); alt-debug validation is build-id-only; file identity checks avoid reopening the main binary under another path; `errno == 0` is used as “not found” rather than “hard error”.

## `sources/elfutils/libdwfl/frame_unwind.c`
- Purpose: compute caller frames from a `Dwfl_Frame` using DWARF CFI first and machine backend unwinding (`ebl_unwind`) as fallback.
- Important symbols/config: `__libdwfl_frame_unwind`, `handle_cfi`, `expr_eval`, `__libdwfl_frame_reg_get`, `__libdwfl_frame_reg_set`, `DWARF_EXPR_STACK_MAX`, `DWARF_EXPR_STEPS_MAX`, `DWFL_UNWOUND_*`.
- Dependencies: libdw CFI APIs (`dwarf_cfi_addrframe`, `dwarf_frame_register`, `dwarf_frame_cfa`), `Ebl` register mapping/backends, process `memory_read` callback.
- Integration role: core of libdwfl thread stack walking; fills `Dwfl_Frame.unwound`, register file, PC state, signal-frame flag, and unwind source metadata.
- Risks/study notes: DWARF expression support is intentionally partial and defensive; invalid bytecode often degrades to “register unset” instead of aborting unwind; special arch handling exists for SPARC RA offset, PPC duplicate RA numbering, and AArch64 PAC stripping.

## `sources/elfutils/libdwfl/gzip.c`
- Purpose: shared decompression implementation for compressed ELF/container inputs, parameterized at compile time for gzip, bzip2, xz/lzma, or zstd.
- Important symbols/config: `unzip` macro aliasing to `__libdw_gunzip` / `__libdw_bunzip2` / `__libdw_unlzma` / `__libdw_unzstd`, `USE_INFLATE`, `MAGIC`, `READ_SIZE`, `struct unzip_state`.
- Dependencies: selected compression library (`zlib`, `bzlib`, `lzma`, or `zstd`), `pread_retry`, libdwfl error codes.
- Integration role: backend used by `open.c` to transparently turn compressed kernel images, modules, or debuginfo into memory-backed ELF handles.
- Risks/study notes: zstd path is separate because its streaming API differs; gzip-only mode uses `gzFile` because raw zlib inflate does not parse gzip headers conveniently; failure handling preserves already-read input buffer for reuse when possible.

## `sources/elfutils/libdwfl/image-header.c`
- Purpose: detect and skip a Linux kernel boot/image wrapper header so libdwfl can open the embedded payload ELF/compressed image.
- Important symbols/config: `__libdw_image_header`, `MAGIC1`, `MAGIC2`, `MIN_VERSION`, header offsets like `H_PAYLOAD_OFFSET` and `H_PAYLOAD_LENGTH`.
- Dependencies: byte-order helpers/macros, `pread_retry`, libdwfl error codes.
- Integration role: fallback path in `open.c` when the file is not directly ELF or compressed; adjusts `*start_offset` to the embedded payload.
- Risks/study notes: only understands the specific Linux x86 boot header layout documented in kernel sources; requires enough mapped/readable bytes; validates payload bounds conservatively before accepting.

## `sources/elfutils/libdwfl/libdwfl.h`
- Purpose: public API surface for libdwfl sessions, module reporting, ELF/DWARF access, symbol/source queries, debuginfo lookup, kernel/process helpers, and thread/frame unwinding.
- Important symbols/config: opaque types `Dwfl`, `Dwfl_Module`, `Dwfl_Thread`, `Dwfl_Frame`; callback structs `Dwfl_Callbacks`, `Dwfl_Thread_Callbacks`; unwind enum `Dwfl_Unwound_Source`.
- Dependencies: public `libdw.h`, public `libebl`-driven semantics via callbacks and unwind/register APIs, optional `debuginfod_client` typedef.
- Integration role: contract between users and the implementation files here; many `.c` files are implementing callbacks or helpers declared in this header.
- Risks/study notes: several APIs have lazy-loading side effects (`dwfl_module_getelf`, `dwfl_module_getdwarf`, build-id lookup); callback lifetime requirements are explicit and important; unwinding APIs assume frozen thread state during frame iteration.

## `sources/elfutils/libdwfl/libdwflP.h`
- Purpose: internal libdwfl definitions, error catalog, core structs, helper prototypes, address-adjustment utilities, and non-public callback/data plumbing.
- Important symbols/config: `Dwfl_Error`, `DWFL_ERRORS`, internal structs `Dwfl`, `Dwfl_Module`, `Dwfl_Process`, `Dwfl_Thread`, `Dwfl_Frame`, `DEFAULT_DEBUGINFO_PATH`, many `INTDECL` exports.
- Dependencies: public `libdwfl.h`, `libebl.h`, internal libdw/libdwelf headers, search-tree utilities, optional debuginfod and ptrace/proc support.
- Integration role: the shared internal ABI for the whole `libdwfl` directory; almost every implementation file depends on these layouts and helper declarations.
- Risks/study notes: `Dwfl_Frame.regs_set` is fixed at three `uint64_t` words, so implicit max register-count assumptions matter; many invariants are documented only here; address-adjustment helpers are key to understanding main/debug/aux symbol bias handling.

## `sources/elfutils/libdwfl/libdwfl_crc32.c`
- Purpose: expose the generic CRC32 implementation under the libdwfl-internal symbol `__libdwfl_crc32`.
- Important symbols/config: macro remapping `crc32 -> __libdwfl_crc32`, inclusion of `../lib/crc32.c`.
- Dependencies: `libdwflP.h` for visibility attributes and build environment; shared implementation in `../lib/crc32.c`.
- Integration role: used by debuginfo validation and related file-integrity checks without duplicating CRC logic.
- Risks/study notes: this is a thin wrapper-by-inclusion; behavior lives in the shared file, not here.

## `sources/elfutils/libdwfl/libdwfl_crc32_file.c`
- Purpose: expose file-based CRC32 calculation under `__libdwfl_crc32_file`.
- Important symbols/config: macro remapping `crc32_file -> __libdwfl_crc32_file`, `crc32 -> __libdwfl_crc32`, inclusion of `../lib/crc32_file.c`.
- Dependencies: internal CRC32 symbol plus shared file-reader implementation.
- Integration role: directly used by `find-debuginfo.c` when validating `.gnu_debuglink` CRCs.
- Risks/study notes: another wrapper-by-inclusion; file-position and I/O behavior are inherited from the shared helper implementation.

## `sources/elfutils/libdwfl/lines.c`
- Purpose: lazily cache source-line table wrappers for a compilation unit.
- Important symbols/config: `__libdwfl_cu_getsrclines`, `struct Dwfl_Lines`, `INTUSE(dwarf_getsrclines)`.
- Dependencies: libdw line APIs, internal CU wrapper layout from `libdwflP.h`.
- Integration role: bridges raw `Dwarf_Lines` to stable `Dwfl_Line` handles indexed through libdwfl-owned storage.
- Risks/study notes: allocation size depends on `nlines`; only the index array is stored, not duplicated line data, so lifetime is tied to the underlying CU/module.

## `sources/elfutils/libdwfl/link_map.c`
- Purpose: discover loaded modules by following the runtime linker’s `r_debug` / `link_map` structures, using auxv, process memory, and fallback reads from module files.
- Important symbols/config: `dwfl_link_map_report`, `auxv_format_probe`, `integrated_memory_callback`, `report_r_debug`, `consider_executable`, `find_executable`, `MAX_PT_LOAD`.
- Dependencies: raw memory callback API, module/segment lookup (`dwfl_addrsegment`, `dwfl_module_address_section`), libelf phdr/dynamic parsing, sysroot/openat2 support, build-id helpers.
- Integration role: fills DWFL’s module map from live/core runtime state, especially when `/proc/maps` or PT_LOAD scanning alone is insufficient to recover shared libraries accurately.
- Risks/study notes: lots of endian/class translation paths and truncated-memory recovery logic; several fallbacks depend on executable availability; loop protection for `link_map` traversal is heuristic (`lookup_elts * MAX_PT_LOAD`), not structural.

## `sources/elfutils/libdwfl/linux-core-attach.c`
- Purpose: attach libdwfl thread/unwind state to an ELF core file by reading PT_NOTE thread records and PT_LOAD memory contents.
- Important symbols/config: `dwfl_core_file_attach`, `core_memory_read`, `core_next_thread`, `core_set_initial_registers`, `core_thread_callbacks`, `NT_PRSTATUS`, `NT_PRPSINFO`, `NT_ARM_PAC_MASK`.
- Dependencies: libelf note/phdr APIs, `Ebl` core-note decoding (`ebl_core_note`), `dwfl_attach_state`, internal frame/register helpers.
- Integration role: provides a `Dwfl_Thread_Callbacks` implementation for core-backed unwinding, including process memory reads and initial register population.
- Risks/study notes: note parsing trusts backend note descriptors heavily; only recognized notes contribute state; AArch64 PAC mask handling is layered on top of generic core-note parsing.

## `sources/elfutils/libdwfl/linux-kernel-modules.c`
- Purpose: implement standard helpers for locating/reporting the running kernel and kernel modules, plus offline `/lib/modules/...` reporting.
- Important symbols/config: `dwfl_linux_kernel_find_elf`, `dwfl_linux_kernel_report_kernel`, `dwfl_linux_kernel_report_modules`, `dwfl_linux_kernel_report_offline`, `dwfl_linux_kernel_module_section_address`, constants like `KNOTESFILE`, `MODULELIST`, `KSYMSFILE`.
- Dependencies: filesystem walking via `fts`, `/proc` and `/sys` Linux interfaces, debuginfo search callback, build-id reporting, module reporting APIs.
- Integration role: Linux-specific module discovery layer for both live-kernel and on-disk analysis workflows.
- Risks/study notes: many heuristics reflect kernel conventions rather than guaranteed ABI, e.g. inferring module names from `.ko` filenames, section-name truncation workarounds, and guessing kernel bounds from `/proc/kallsyms`.

## `sources/elfutils/libdwfl/linux-pid-attach.c`
- Purpose: attach to a live Linux process/thread set, stop threads with ptrace if needed, read memory/registers, and expose them through `Dwfl_Thread_Callbacks`.
- Important symbols/config: `dwfl_linux_proc_attach`, `__libdwfl_ptrace_attach`, `__libdwfl_ptrace_detach`, `pid_memory_read`, `pid_set_initial_registers`, `__libdwfl_get_pid_arg`, `HAVE_PROCESS_VM_READV`.
- Dependencies: Linux `/proc`, `ptrace`, optional `process_vm_readv`, backend register initializer `ebl_set_initial_registers_tid`, internal remote-memory cache types.
- Integration role: runtime state provider for live-process unwinding; reused by other proc-based code through `__libdwfl_pid_arg`.
- Risks/study notes: assumes stop/continue semantics that vary across kernels and works around older-kernel SIGSTOP behavior; memory-reading path is arch-width-sensitive; cached remote memory must be invalidated on detach.

## `sources/elfutils/libdwfl/linux-proc-maps.c`
- Purpose: report modules from `/proc/PID/maps`, inspect auxv for `AT_SYSINFO_EHDR`, and provide the proc-specific `find_elf` callback including deleted-file and vdso cases.
- Important symbols/config: `dwfl_linux_proc_report`, `dwfl_linux_proc_maps_report`, `dwfl_linux_proc_find_elf`, `grovel_auxv`, `proc_maps_report`, `read_proc_memory`.
- Dependencies: `/proc/*/maps`, `/proc/*/auxv`, `/proc/*/mem`, `elf_from_remote_memory`, optional attached-ptrace state from `__libdwfl_get_pid_arg`.
- Integration role: first-stage live-process module layout discovery and special in-memory ELF recovery for `[vdso]` and deleted mappings.
- Risks/study notes: auxv parsing intentionally tries both 32-bit and 64-bit layouts before falling back to reading `/proc/PID/exe`; deleted-file recovery depends on successful process memory reads and may require temporary ptrace attach.

## `sources/elfutils/libdwfl/lzma.c`
- Purpose: instantiate the generic decompressor implementation for LZMA/XZ support.
- Important symbols/config: defines `LZMA` and includes `gzip.c`.
- Dependencies: whatever `gzip.c` expects under `LZMA` mode, especially `liblzma`.
- Integration role: build-time specialization that produces `__libdw_unlzma`.
- Risks/study notes: all real logic is in `gzip.c`; this file is only a compile-time selector.

## `sources/elfutils/libdwfl/offline.c`
- Purpose: support offline module reporting from ELF files or archives, including relocatable-address recovery for separate debuginfo.
- Important symbols/config: `dwfl_report_offline`, `dwfl_report_offline_memory`, `__libdwfl_report_offline`, `dwfl_offline_section_address`, `process_file`, `process_archive`.
- Dependencies: libelf kind detection and archive iteration, internal report/open helpers, relocation/addressing semantics from `libdwflP.h`.
- Integration role: offline analysis path parallel to live/core reporting; also underpins kernel archive handling (`debug.a`).
- Risks/study notes: archive members can become separate modules sharing a single underlying fd; relocatable section matching between main and debug ELF falls back to “same SHF_ALLOC order”, which is pragmatic but not a formal cross-file mapping.

## `sources/elfutils/libdwfl/open.c`
- Purpose: centralize opening an ELF from fd or memory, including decompression, image-header skipping, kind validation, and fd-lifetime policy.
- Important symbols/config: `__libdw_open_file`, `__libdw_open_elf_memory`, `__libdw_open_elf`, `decompress`, `what_kind`, `libdw_open_elf`, `USE_BZLIB`/`USE_LZMA`/`USE_ZSTD`.
- Dependencies: libelf internals (`Elf` fields like `start_offset`, `map_address`, `maximum_size`), decompressor wrappers, image-header parser, `__libdwfl_reset_sh_addr`.
- Integration role: choke point for practically every path that turns bytes into an `Elf *`; callers rely on it to hide compression and wrapper formats.
- Risks/study notes: manipulates libelf internals to fake sub-ELF opening after image-header detection, so this is tightly coupled to libelf implementation details; memory-backed opening explicitly does not support compressed-in-memory inputs.

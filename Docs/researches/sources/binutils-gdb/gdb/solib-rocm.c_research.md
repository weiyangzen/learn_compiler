# Research: sources/binutils-gdb/gdb/solib-rocm.c

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/solib-rocm.c`
- Purpose: wraps an existing host `solib_ops` to add ROCm GPU code-object support, including discovery via `amd-dbgapi`, opening code objects from URI-like descriptors, and merging them with host shared libraries.
- Core wrapper is `rocm_solib_ops : solib_ops`, constructed with a host `solib_ops_up`; most methods forward to the wrapped host implementation, while `current_sos`, `create_inferior_hook`, `bfd_open`, `relocate_section_addresses`, and `handle_event` add ROCm behavior.
- Per-inferior state is `solib_info`, holding `solib_list` of `rocm_so` and a `rocm_solib_fd_cache`; the FD cache deduplicates target-side `open`/`close` operations using reference counts.
- Code-object transport is abstracted through BFD iovecs: `rocm_code_object_stream_file` reads a subrange of a target file via `target_fileio_pread`, and `rocm_code_object_stream_memory` snapshots an in-memory ELF image from inferior memory.
- `rocm_bfd_iovec_open` parses URI-style names such as `file://...` or `memory://...`, percent-decodes paths, parses `offset`/`size`, validates inferior PID for memory objects, and returns the appropriate stream object.
- `bfd_open` first defers plain pathnames to the host SVR4 handler; for URI-backed code objects it opens an `elf64-amdgcn` BFD, validates format, checks HSA OSABI/version, and ensures the AMDGPU machine type is supported by both BFD and `amd-dbgapi`.
- `rocm_update_solib_list` asks `amd_dbgapi_process_code_object_list` for device code objects, queries each object’s load address and URI, synthesizes a unique name per code object handle, and stores `lm_info_svr4` with `l_addr`.
- Observer integration is important: `inferior_created` and `inferior_execd` observers replace the program space’s solib ops with the ROCm wrapper once `amd-dbgapi` has attached; `handle_event` also forwards host events and then refreshes ROCm code objects.
- Integration role: this code does not replace host solib logic; it composes with it, appending ROCm device-side objects to the normal host-side solib list.
- Risks: URI parsing is permissive but custom, so malformed descriptors can fail late; support depends jointly on target file I/O, `amd-dbgapi`, AMDGPU BFD knowledge, and correct host/device process association.
- Study notes: the architectural pattern matters here more than the mechanics: ROCm support is an overlay on top of existing solib handling, not a standalone solib backend.

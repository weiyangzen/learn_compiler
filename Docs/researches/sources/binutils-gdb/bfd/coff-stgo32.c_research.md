# Research: sources/binutils-gdb/bfd/coff-stgo32.c

Source group: `group-000090-a411aaf03cbb`
Grouped report: `Docs/researches/groups/group-000090-a411aaf03cbb_research.md`

## `sources/binutils-gdb/bfd/coff-stgo32.c`

- **Purpose:** DJGPP `go32` executable COFF backend variant that prepends a DOS MZ loader stub to an i386 COFF image. The actual COFF image is treated as starting at `bfd->origin`, so all normal COFF parsing/writing can run relative to the embedded image rather than file offset 0.
- **Key configuration/macros:** `TARGET_SYM`, `TARGET_NAME`, `COFF_GO32_EXE`, `COFF_LONG_SECTION_NAMES`, `COFF_SUPPORT_GNU_LINKONCE`, `COFF_LONG_FILENAMES`, and custom `COFF_SECTION_ALIGNMENT_ENTRIES`. It overrides `COFF_CHECK_FORMAT`, `COFF_WRITE_CONTENTS`, `coff_mkobject`, `coff_bfd_copy_private_bfd_data`, and section-header swap hooks before including `coff-i386.c`.
- **Important symbols:** `go32exe_check_format` validates an MZ stub, confirms the `go32stub` marker, copies the stub into temporary storage, sets `abfd->origin` to the embedded COFF start, and then defers to `coff_object_p`. `go32exe_create_stub` builds output stub contents from, in order, a preserved input stub, `GO32STUB`, `STUB`, or the built-in 2048-byte default from `go32stub.h`. `go32exe_write_object_contents` writes the stub first, then the COFF image. `go32exe_mkobject` forbids archive output, initializes normal GO32 COFF state, attaches a stub, and sets `origin`.
- **Dependencies/integration:** This file is a thin wrapper over `coff-i386.c` plus GO32-specific helpers from `coff-go32.c` (`_bfd_go32_mkobject`, custom section-header swapping). It also depends on DOS header definitions from `coff/msdos.h`.
- **State handling:** `go32exe_copy_private_bfd_data` preserves a stub when copying between same-target BFDs; `go32exe_cleanup` resets `origin`, invokes generic COFF cleanup, and frees temporary stub storage.
- **Risks / study notes:** The implementation uses process-global temporaries `go32exe_temp_stub` and `go32exe_temp_stub_size`, so it is not reentrant or thread-safe. Correctness depends on `origin` being managed precisely during format probing and output. Stub discovery trusts DOS header-derived sizes plus the `go32stub` marker; malformed or truncated wrappers are rejected early, and archive embedding is explicitly unsupported.

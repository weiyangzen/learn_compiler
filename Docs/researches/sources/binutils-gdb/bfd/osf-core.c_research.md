# Research: sources/binutils-gdb/bfd/osf-core.c

Source group: `group-000143-dabacf36dca3`
Grouped report: `Docs/researches/groups/group-000143-dabacf36dca3_research.md`

## `sources/binutils-gdb/bfd/osf-core.c`
Purpose: Read-only BFD backend for OSF/1 core dumps, exposing core sections and crash metadata.

Important symbols/configuration:
- Backend-private state: `struct osf_core_struct` with signal and command.
- Section factory: `make_bfd_asection`.
- Entry point: `osf_core_core_file_p`.
- Accessors: `osf_core_core_file_failing_command`, `osf_core_core_file_failing_signal`.
- Target vector: `const bfd_target core_osf_vec`.

Dependencies:
- OSF/1 system headers, especially `<sys/core.h>` when `OSF_CORE` is available.
- BFD section creation and generic core hooks.

Integration role:
- Validates the file by checking the header begins with `"Core"`.
- Allocates backend-private `tdata`, copies crash command/signal, then iterates `core_header.nscns`.
- Recognized section types become `.data`, `.stack`, or `.reg`; empty sections are skipped.
- Exposes metadata through the standard core-file BFD jump-table hooks.

Risks:
- Struct-layout dependence is high and intentionally host-specific.
- Unknown section types are dropped after warning rather than preserved generically.
- Byte-swapping is unsupported and aborts if invoked.

Study notes:
- Simpler than `netbsd-core.c`: fewer format branches, fixed little-endian target vector, minimal metadata handling.
- `make_bfd_asection` is a small reusable helper that keeps section setup uniform.

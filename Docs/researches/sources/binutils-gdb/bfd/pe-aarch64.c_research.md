# Research: sources/binutils-gdb/bfd/pe-aarch64.c

Source group: `group-000144-5f1c5d9f206f`
Grouped report: `Docs/researches/groups/group-000144-5f1c5d9f206f_research.md`

## `sources/binutils-gdb/bfd/pe-aarch64.c`
Purpose: thin target-definition wrapper that instantiates the generic AArch64 COFF/PE backend for PE32+ little-endian images and bigobj objects.

Important symbols/configuration: target identities (`aarch64_pe_le_vec`, `aarch64_pe_bigobj_le_vec`), names (`pe-aarch64-little`, `pe-bigobj-aarch64-little`), architecture/page size/endian macros, `COFF_WITH_peAArch64`, `COFF_WITH_PE`, `COFF_WITH_PE_BIGOBJ`, and `AOUTSZ`/`PEAOUTHDR` override to force 64-bit PE optional-header layout. `COFF_SECTION_ALIGNMENT_ENTRIES` encodes default section alignment exponents for common PE sections.

Dependencies: pulls in COFF/PE machinery from `coff/aarch64.h`, `coff/internal.h`, `coff/pe.h`, `libcoff.h`, `libpei.h`, then includes `coff-aarch64.c` as the template implementation.

Integration role: compile-time specialization file. It supplies preprocessor parameters so the shared `coff-aarch64.c` code emits the correct BFD target vectors and PE behavior for AArch64.

Risks: almost all behavior is hidden in `coff-aarch64.c`; mistakes here are mostly configuration mistakes. The file duplicates `#include "sysdep.h"` / `#include "bfd.h"` twice, which is harmless but signals wrapper-style assembly rather than standalone logic.

Study notes: read this together with `coff-aarch64.c`; the interesting content here is the macro surface, especially section alignment policy and the forced PE32+ header sizing.

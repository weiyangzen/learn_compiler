# Research: sources/elfutils/libelf/elf32_getshdr.c

Source group: `group-004715-a1382ce568be`
Grouped report: `Docs/researches/groups/group-004715-a1382ce568be_research.md`

## `sources/elfutils/libelf/elf32_getshdr.c`
Purpose: loads section headers lazily, assigns each `Elf_Scn` its header pointer, and provides read-lock/write-lock/public accessors.

Important symbols/configuration:
- `load_shdr_wrlock(Elf_Scn *scn)` performs allocation, loading, conversion, and per-section pointer hookup.
- `scn_valid` enforces non-null section, existing ELF header (`ELF_E_WRONG_ORDER_EHDR`), and matching class.
- `__elfw2(...,getshdr_rdlock)` upgrades from read lock to write lock when headers are not yet loaded.
- `__elfw2(...,getshdr_wrlock)` assumes write lock already held.
- Public `elfw2(...,getshdr)` wraps the rdlock path.

Dependencies:
- `libelfP.h`, `common.h`, libc allocation/error/assert headers.
- Internal helpers: `__elf_getshdrnum_rdlock`, `pread_retry`, `CONVERT`, `CONVERT_TO`, lock helpers, error setters.

Integration role:
- Fundamental section-header loader used by many higher-level section APIs.
- Establishes the mapping from global section-header array storage to each `Elf_Scn` node.

Risks:
- Similar mmap/fd conversion complexity as `getphdr`; bugs here would corrupt every section-based API.
- The lock upgrade path drops the read lock before taking the write lock, requiring rechecks.
- Pointer hookup assumes `scns.data[cnt]` aligns with header-table order.

Study notes:
- Section 0 is not special here except as part of the header array; extended-index semantics are handled elsewhere.
- The code explicitly supports unaligned mapped input by copying before conversion when needed.

# Research: sources/bpf-next/include/linux/kho/abi/memfd.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kho/abi/memfd.h`
- Purpose: stable serialization ABI for preserving `memfd` state across live update/kexec via LUO and KHO.
- Important symbols/config: per-folio state flags are `MEMFD_LUO_FOLIO_DIRTY` and `MEMFD_LUO_FOLIO_UPTODATE`. Supported seal set is frozen in `MEMFD_LUO_ALL_SEALS`. Handler compatibility string is `MEMFD_LUO_FH_COMPATIBLE` (`"memfd-v2"`).
- Data layout/integration: `struct memfd_luo_folio_ser` packs a 52-bit PFN, 12-bit flags field, and page index. `struct memfd_luo_ser` stores file position, size, seals, flags, folio count, and a `struct kho_vmalloc` descriptor for the folio array.
- Risks/study notes: depends on `kexec_handover.h` and on user-visible seal constants. The bitfield-packed folio format is layout-sensitive, and comments explicitly require version bumps if the supported seal set or structure layout changes.

# Research: sources/bpf-next/include/uapi/linux/a.out.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/a.out.h`
- Purpose: legacy a.out executable/object format UAPI: magic numbers, header decoding macros, symbol/relocation structs, and file layout helpers.
- Important symbols/configuration: machine types (`enum machine_type`), exec header accessors (`N_MAGIC`, `N_MACHTYPE`, `N_TXTOFF`, etc.), format magics (`OMAGIC`, `NMAGIC`, `ZMAGIC`, `QMAGIC`, `CMAGIC`), symbol types (`N_TEXT`, `N_DATA`, `N_INDR`, set-element symbols), `struct nlist`, `struct relocation_info`.
- Dependencies/integration: relies on `asm/a.out.h` for `struct exec`; pulls page/segment size details from architecture headers or userspace `getpagesize()`.
- Risks: macro-heavy API with arch-dependent behavior and conditional definitions; bitfields in `relocation_info` are ABI-sensitive; largely obsolete but still relevant to old binary tooling and loaders.
- Study notes: understand it as binary-format metadata, not runtime kernel API. The offset macros encode the file layout contract.

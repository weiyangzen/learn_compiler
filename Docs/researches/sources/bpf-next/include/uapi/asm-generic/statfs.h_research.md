# Research: sources/bpf-next/include/uapi/asm-generic/statfs.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/asm-generic/statfs.h`
Purpose: generic filesystem-stat structure layouts for native and compat ABIs.

- Important symbols/config: `__statfs_word` selection based on word size; `struct statfs`; `ARCH_PACK_STATFS64`; `struct statfs64`; `ARCH_PACK_COMPAT_STATFS64`; `struct compat_statfs64`.
- Dependencies: `linux/types.h`, `__BITS_PER_LONG`.
- Integration role: ABI for `statfs`/`fstatfs` and compat variants, with arch hooks to suppress unwanted tail padding.
- Risks: signedness/size of `__statfs_word` intentionally varies; packing macros are arch override points and must match syscall marshalling exactly.
- Study notes: native `statfs64` is not just “wider counts”; it also preserves arch-specific packing constraints for ABI compatibility.

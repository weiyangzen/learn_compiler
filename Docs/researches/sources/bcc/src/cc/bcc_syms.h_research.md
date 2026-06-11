# Research: sources/bcc/src/cc/bcc_syms.h

Source group: `group-000072-200bd83a6944`
Grouped report: `Docs/researches/groups/group-000072-200bd83a6944_research.md`

## `sources/bcc/src/cc/bcc_syms.h`
- Purpose: public C header for symbol-cache, build-id symbol-cache, and address conversion APIs.
- Important symbols/configuration: `struct bcc_symbol`, `struct bcc_symbol_option`, `BCC_SYM_ALL_TYPES`, `STT_GNU_IFUNC`, and PPC64-specific `STT_PPC64_ELFV2_SYM_LEP`.
- Dependencies/integration: includes `linux/bpf.h` for `bpf_stack_build_id` and `bcc_proc.h` for `mod_info`; defines the ABI consumed by C, C++, and language bindings.
- Risks: ownership rules are partly comment-based rather than type-enforced, especially for `demangle_name` and `sym->module`; symbol-type bitmask semantics depend on ELF constants and platform-specific symbol handling.
- Study notes: the header separates normal runtime symbolization from build-id stackmap support, and exposes the `.so` address translation helpers used by higher layers.

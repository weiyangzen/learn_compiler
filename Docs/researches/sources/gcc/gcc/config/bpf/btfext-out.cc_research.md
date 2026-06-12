# Research: sources/gcc/gcc/config/bpf/btfext-out.cc

## Purpose
This file implements emission of the `.BTF.ext` ELF section for the BPF backend. It collects per-section func_info, line_info, and CO-RE relocation records during compilation, interns strings into the auxiliary BTF string table, validates function metadata against BTF types, and serializes the final binary layout.

## Important APIs/Data Structures
- `struct btf_ext_info_sec` is the top-level linked-list node keyed by ELF section name, with nested counters and heads for func, line, and core-reloc records.
- `struct btf_ext_funcinfo`, `struct btf_ext_lineinfo`, and `struct btf_ext_core_reloc` store the in-memory forms of each `.BTF.ext` record type.
- `struct string_cache` deduplicates strings added through `btf_ext_add_string`.
- Exported APIs:
  - `btf_ext_init()`
  - `btf_ext_output()`
  - `bpf_core_reloc_add(...)`
  - `bpf_core_get_sou_member_index(...)`
  - `btf_add_func_info_for(...)`
  - `btf_add_line_info_for(...)`
  - `btf_ext_add_string(...)`

## Control Flow
- `btf_ext_init` creates or looks up the `.BTF.ext` section and synthesizes its internal label.
- As the BPF backend compiles functions and emits instructions:
  - `btf_add_func_info_for` records function-label/type candidates by section.
  - `btf_add_line_info_for` records labeled source locations, canonicalizing relative paths against `get_src_pwd()`.
  - `bpf_core_reloc_add` records CO-RE relocations, resolves the referenced BTF type, strips top-level const/volatile wrappers for field relocs, and interns the accessor string.
- At file end, `btf_ext_output`:
  - exits early if no translation-unit CTF container exists
  - writes the `.BTF.ext` header after computing region sizes and validating which func_info entries correspond to real `BTF_KIND_FUNC` types
  - writes func_info, line_info, and, when CO-RE is enabled, core-reloc regions
  - appends the padding word expected by libbpf structures

## Dependencies
- Depends on GCC BTF/CTF infrastructure (`ctfc.h`, `btf.h`, `dwarf2asm.h`) and ELF section/output helpers.
- Uses `lookup_type_die`, `ctf_lookup_tree_type`, `traverse_btf_func_types`, `ctf_add_string`, and `ctfc_get_strtab_len`.
- Integrated from `bpf.cc`, which calls the func/line/core collection APIs and triggers `btf_ext_init`/`btf_ext_output`.

## Integration Points
- This file is the serialization endpoint for the CO-RE pipeline initiated in `core-builtins.cc` and annotated during code emission in `bpf.cc`.
- It shares the auxiliary BTF string table with the rest of BTF generation rather than maintaining a private string section.
- Section names are preserved, so one object can carry `.BTF.ext` data for multiple BPF program sections.

## Risks
- The linked-list/counter model requires exact consistency between insertion and serialization; mismatched counts trip assertions only late.
- Relocation type resolution depends on CTF/BTF type metadata being available and correctly pruned; type stripping rules are subtle for const/volatile wrappers.
- File/line encoding packs line and column into one field and canonicalizes paths at emission time, which can diverge from producer expectations.

## Test/Build Signals
- Debug-info tests should validate `.BTF.ext` header offsets and lengths, func_info filtering, line_info path handling, and emitted CO-RE relocation entries.
- Multi-program object tests should confirm section partitioning works correctly.
- CO-RE tests should verify relocation kinds, accessor strings, and BTF type IDs line up with the backend’s emitted `UNSPEC_CORE_RELOC` sites.

# Research: sources/bpf-next/tools/lib/bpf/bpf_core_read.h

Source group: `group-004424-da2203cce8d5`
Grouped report: `Docs/researches/groups/group-004424-da2203cce8d5_research.md`

## `sources/bpf-next/tools/lib/bpf/bpf_core_read.h`
- Purpose: macro toolkit for CO-RE field/type/enum relocations and relocatable reads/writes in BPF programs. This is a compile-time interface to Clang/GCC builtins that emit BTF relocation metadata later consumed by libbpf during load.
- Important symbols/configuration: relocation enums `bpf_field_info_kind`, `bpf_type_id_kind`, `bpf_type_info_kind`, `bpf_enum_value_kind`; bitfield access helpers `BPF_CORE_READ_BITFIELD[_PROBED]` and `BPF_CORE_WRITE_BITFIELD`; metadata queries like `bpf_core_field_exists`, `bpf_core_type_exists`, `bpf_core_enum_value`; pointer-chasing read macros `BPF_CORE_READ[_INTO]`, `BPF_CORE_READ_USER`, `BPF_CORE_READ_STR_INTO`, plus non-CO-RE `BPF_PROBE_READ*` twins; `bpf_core_cast()` uses `bpf_rdonly_cast()` plus target-kernel BTF IDs.
- Dependencies: `bpf_helpers.h` for helper prototypes and generic macro utilities; compiler builtins such as `__builtin_preserve_access_index`, `__builtin_preserve_field_info`, `__builtin_btf_type_id`, `__builtin_preserve_type_info`, `__builtin_preserve_enum_value`.
- Integration role: this header is for BPF program source, not userspace loader code. It lets authors write field accesses against local types while deferring exact offsets/types to load time via libbpf CO-RE relocation.
- Risks: macros are compiler-sensitive and branch on `__clang__`/GCC behavior; type preservation tricks (`___bpf_typeof`, field-ref forms) are subtle; user-memory variants still require kernel/BTF-known types for relocation; pointer-chasing macros support only a bounded number of accessor steps.
- Study notes: the core mental model is “emit relocation metadata at compile time, patch instruction offsets at load time.” The variadic macro stack (`___narg`, `___arrow`, `___core_read`) is dense but systematic. Bitfield support is one of the most nontrivial parts because it relocates offset, size, signedness, and shifts together.

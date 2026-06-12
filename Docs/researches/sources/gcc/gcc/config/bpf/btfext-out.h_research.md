# Research: sources/gcc/gcc/config/bpf/btfext-out.h

## Purpose
This header declares the public `.BTF.ext` data structures and APIs used by the BPF backend’s CO-RE and debug-info support. It defines the wire-format record layouts and exposes helpers for collecting and emitting func, line, and relocation metadata.

## Important APIs/Data Structures
- Wire-format structs:
  - `struct btf_ext_section_header`
  - `struct btf_ext_reloc`
  - `struct btf_ext_header`
- `enum btf_core_reloc_kind` enumerates all supported CO-RE relocation kinds for fields, types, and enum values.
- Exported APIs include `btf_ext_init`, `btf_ext_output`, `bpf_core_reloc_add`, `bpf_core_get_sou_member_index`, `btf_add_func_info_for`, `btf_add_line_info_for`, and `btf_ext_add_string`.
- Uses `extern "C"` guards so C++ and C-linked consumers share the same interface.

## Control Flow
- This file does not implement behavior, but it defines the contract that `bpf.cc` and `core-builtins.cc` use to add `.BTF.ext` metadata incrementally and that `btfext-out.cc` ultimately serializes.

## Dependencies
- Includes `<stdint.h>` and `ctfc.h`.
- Depends on GCC tree/RTL forward declarations being visible at include sites.
- Coupled directly to the serialization logic in `btfext-out.cc`.

## Integration Points
- Serves as the shared interface between BPF code generation and the `.BTF.ext` writer.
- The relocation-kind enum is also consumed by CO-RE builtin lowering in `core-builtins.h`/`.cc`.

## Risks
- The struct layouts are externally visible debug-info formats; field changes are binary-format changes.
- Enum-value drift between this header and the CO-RE builtin logic would corrupt emitted relocations.

## Test/Build Signals
- ABI/build validation should ensure the serializer and all callers agree on struct sizes and enum values.
- `.BTF.ext` output tests indirectly confirm the declarations remain synchronized with implementation.

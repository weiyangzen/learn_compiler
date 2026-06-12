# Research: sources/gcc/include/btf.h

## Purpose

This header defines the on-disk and in-memory layout contracts for BPF Type Format (BTF) records used by GCC-side producers or consumers. It is a pure schema header: it describes how BTF headers, type records, trailing payloads, and encoded bitfields are represented, but it does not provide parsing or serialization code.

## Important APIs/data structures

- File-level constants: `BTF_MAGIC`, `BTF_VERSION`, `BTF_MAX_TYPE`, `BTF_MAX_NAME_OFFSET`, `BTF_MAX_VLEN`, `BTF_VOID_TYPEID`, `BTF_INIT_TYPEID`.
- Core record types: `struct btf_header` and `struct btf_type`.
- Type-info accessors: `BTF_INFO_KIND`, `BTF_INFO_VLEN`, `BTF_INFO_KFLAG`, `BTF_TYPE_INFO`.
- Kind enumeration macros: `BTF_KIND_*` from `UNKN` through `ENUM64`.
- Trailing-record schemas: `struct btf_enum`, `struct btf_array`, `struct btf_member`, `struct btf_param`, `struct btf_var`, `struct btf_var_secinfo`, `struct btf_enum64`, `struct btf_decl_tag`.
- Encoding helpers: `BTF_INT_ENCODING`, `BTF_INT_OFFSET`, `BTF_INT_BITS`, `BTF_INT_DATA`, plus integer-attribute flags and linkage enums `btf_func_linkage` / `btf_var_linkage`.

## Control flow

There is no executable control flow in this file; the “flow” is structural. Consumers read a `btf_header`, use its offsets to locate the type and string sections, then iterate `struct btf_type` records. Each `btf_type.info` field determines the next decoding branch: the kind identifies which trailing structure, if any, follows the base record, `vlen` tells how many entries to read for variable-length payloads, and `kind_flag` refines meaning for enums, forward declarations, and struct/union members.

The type graph is intentionally indirect. Many record kinds carry a referenced `type` ID instead of inline detail, so consumers are expected to resolve cross-record links while separately consulting the string section using `name_off` offsets. Data-section and variable records then connect type metadata back to storage-oriented sections such as `.bss` or `.data`.

## Dependencies

- `<stdint.h>` for fixed-width integer layouts.
- A consumer or producer that honors Linux BTF layout rules; the header notes derivation from the Linux kernel BTF specification.
- C or C++ compilation, with `extern "C"` for C++ consumers.

## Integration points

- Intended to be shared across code that emits, parses, or reasons about BTF blobs.
- Encodes type identities by integer ID, so it integrates with any surrounding type table implementation that can resolve those IDs.
- The section-relative offsets in `btf_header` make this header suitable for ELF section payloads or raw BTF blobs.
- Variable and datasec records provide the bridge from abstract types to concrete object or section layout.

## Risks

- The header is schema-only, so any parser using it must separately enforce bounds, alignment, and referential integrity.
- BTF is versioned but the header exposes only `BTF_VERSION 1`; future format changes would require careful compatibility handling elsewhere.
- The member bitfield helper definitions appear textually unusual: `BTF_MEMBER_BITFIELD_SIZE` and `BTF_MEMBER_BIT_OFFSET` are not written in the normal function-like macro form, which increases the chance of misuse or preprocessor surprises.
- Several kinds rely on trailing payload conventions; a consumer that dispatches on `kind` incorrectly can desynchronize the parse stream quickly.

## Test/build signals

- Successful compilation only confirms layout declarations, not semantic correctness.
- Real validation signals would come from parsing or emitting BTF data whose header magic, offsets, type kinds, and string references remain self-consistent.
- Cross-checking `vlen`-governed trailing records and the `BTF_MAX_*` bounds are the most direct schema-level verification points implied by this header.
- Because the file has no functions, build failures will usually indicate type or macro conflicts rather than logic errors.

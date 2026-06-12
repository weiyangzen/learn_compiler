# Research: sources/gcc/gcc/ctfout.cc

## Purpose
`ctfout.cc` serializes the in-memory CTF container into GCC assembler output. It performs a preprocessing pass to establish output order and section sizes, then emits the `.ctf` section contents in the layout expected by libctf readers.

## Important APIs/data structures
- Section state:
  - `ctf_info_section`
  - `ctf_info_section_label`
  - `ctf_label_num`
- Preprocess argument structs:
  - `ctf_dtd_preprocess_arg_t`
  - `ctf_dvd_preprocess_arg_t`
- Core preprocessing callbacks:
  - `ctf_dvd_preprocess_cb`
  - `ctf_dtd_preprocess_cb`
  - `ctf_preprocess`
- Size/layout helper:
  - `ctf_calc_num_vbytes`
- Emission helpers:
  - section/header setup: `init_ctf_sections`, `ctf_asm_preamble`, `output_ctf_header`
  - fixed record writers: `ctf_asm_stype`, `ctf_asm_type`, `ctf_asm_slice`, `ctf_asm_array`, `ctf_asm_varent`, member/enum/arg writers
  - subsection emitters: `output_ctf_obj_info`, `output_ctf_func_info`, `output_ctf_objtidx`, `output_ctf_funcidx`, `output_ctf_vars`, `output_ctf_types`, `output_ctf_strs`
  - type-vlen dispatch: `output_asm_ctf_vlen_bytes`, `output_asm_ctf_type`
- Public entry points:
  - `ctf_output`
  - `ctf_finalize`

## Control flow
- `ctf_output(filename)` is the top-level driver:
  - returns early when `ctf_debug_info_level` disables CTF;
  - fetches the translation-unit container and initializes the `.ctf` section metadata;
  - stores the CU name into the string table;
  - runs `ctf_preprocess`;
  - emits header, object/function info, indices, variables, types, and strings in order;
  - asserts final emitted string length matches the container's computed length.
- `ctf_preprocess` builds emitter-side arrays:
  - traverses variables, filters ignored non-defining declarations, appends them for name sorting, and records global objects;
  - allocates global-function/type arrays;
  - traverses types in hash-table order, placing them into `ctfc_types_list` by type ID and accumulating `ctfc_num_vlen_bytes`.
- `ctf_calc_num_vbytes` computes the variable-length payload size for each kind of type and asserts list lengths match the encoded `vlen`.
- Emission of types is two-stage:
  - write the fixed `ctf_stype_t` or `ctf_type_t` prefix depending on size;
  - dispatch on kind to emit the vlen payload for encodings, functions, arrays, slices, structs/unions, or enums.
- `ctf_finalize` resets section state and deletes the translation-unit container so the compiler process can be reused cleanly.

## Dependencies
- Consumes the container and type definitions from `ctfc.h`.
- Uses assembler emission helpers from `dwarf2asm.h` and `output.h`.
- Depends on GCC target/core headers and diagnostics.
- Relies on `ctf.h` layout macros through the container data already prepared by `ctfc`.

## Integration points
- This file is the serialization layer between the producer-side `ctfc` container and the final assembler/object-file pipeline.
- It assumes `dwarf2ctf` or similar code has already populated consistent type IDs, names, and member lists.
- LTO behavior is explicitly documented: CTF remains an early per-CU debug section without `.gnu.debuglto_` renaming, relying on the linker for deduplication.

## Risks
- The comment on `ctf_calc_num_vbytes` is accurate: it must stay synchronized with the actual on-disk header/type layout. Drift here corrupts offsets.
- Preprocessing depends on counts already stored in the container; inconsistencies can mis-size arrays or misplace type IDs.
- Emission code assumes required references are non-null and valid; many issues appear only as assertions or malformed `.ctf` output.
- Sorting variables alphabetically and emitting types by type-ID order are format contracts; breaking either silently harms reader behavior.

## Test/build signals
- Assertions validate member counts, global-function counts, non-null type references, and final string-table length.
- Successful assembly generation is the main build-time signal.
- There are no isolated tests here; correctness is typically observed through downstream `readelf`/libctf/BTF consumer success and GCC debug-format tests.

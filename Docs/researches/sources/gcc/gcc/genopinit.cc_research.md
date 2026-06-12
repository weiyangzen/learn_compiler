# Research: sources/gcc/gcc/genopinit.cc

## Purpose
`genopinit.cc` generates optab initialization artifacts from the machine description. It emits both a header (`init-opinit.h` by default) and a source file (`init-opinit.c` by default) that define optab enums, handler lookup tables, libcall metadata, target optab state, and helper wrappers for overloaded `code_for_*` and `gen_*` interfaces.

## Important APIs/data structures
The central collected data structure is `static vec<optab_pattern> patterns`, populated from md `DEFINE_INSN` and `DEFINE_EXPAND` records whose names map to optab patterns through `find_optab`.

Key GCC-owned structures used here include:

- `optab_pattern`, which carries encoded sort/lookup metadata plus pattern names.
- `optab_def`, the global optab table later sorted by kind and rtx code.
- `md_rtx_info`, produced by the md reader.
- `overloaded_name` and `overloaded_instance`, used to emit typed wrappers for overloaded generators/readers discovered by the rtl reader.

Important helper functions are `gen_insn`, `pattern_cmp`, `optab_kind_cmp`, `optab_rcode_cmp`, `handle_arg`, `open_outfile`, `handle_overloaded_code_for`, and `handle_overloaded_gen`.

## Control flow
`main` starts by validating hard-coded bit-packing assumptions for optab/mode encoding, parses CLI overrides for output file names via `init_rtx_reader_args_cb`, and opens the two generated files with a standard banner.

It then reads the md stream and only reacts to `DEFINE_INSN` and `DEFINE_EXPAND`, passing each candidate to `gen_insn`. After collection:

1. Sort `patterns` by `sort_num` so lookup tables remain searchable by encoded key.
2. Remove “extra” optabs whose `base == NULL`.
3. Sort remaining `optabs` by kind/op to build a stable enum and category boundaries.
4. Emit the header: optab enum, count macros, libcall structures, rtx/optab mapping declarations, overloaded wrappers, and target optab declarations.
5. Emit the source: include set, `pats[]`, `init_all_optabs`, partial-vector detection, binary-search lookup, raw handler access, mutable enable/disable hook, libcall definition arrays, and code-to-optab / optab-to-code mappings.

Large pattern sets trigger function splitting in `init_all_optabs`, chunking `HAVE_*` assignments into helper functions of 1000 patterns each to avoid pathological downstream dataflow behavior.

## Dependencies
The file relies on `gensupport.h` and the shared md reader for optab discovery, overloaded-name metadata, and access to the global `optabs` array. It also depends on rtl opcode naming from `rtl.def` to build `rtx_upname[]`.

Generated output depends on many backend headers, including `insn-codes.h`, `optabs.h`, and broader target/backend headers included into the emitted source file. This generator therefore sits directly on the boundary between md parsing and backend runtime optab dispatch.

## Integration points
The emitted header and source are consumed by the compiler backend to:

- Represent optabs as a dense generated enum.
- Map `rtx_code` values to optabs and back.
- Query whether a target actually has a handler for an encoded optab+mode.
- Initialize per-target and per-function pattern enable state.
- Expose generated overloaded helpers for instruction codes and expanders.

The runtime lookup scheme is centered on a packed `scode` and a generated sorted `pats[]` table searched by `lookup_handler`. `raw_optab_handler` and `swap_optab_enable` are the main runtime interfaces built on top of that encoding.

## Risks
The file encodes structural assumptions into constants: `NUM_OPTABS <= 0xfff` and `NUM_MACHINE_MODES <= 0x3ff`. If either grows past those bounds, generation aborts. That makes the packed lookup format efficient but fragile against table growth.

`main` mutates the global `optabs` array in place by purging and sorting it twice. Any other generator logic sharing that array in-process would need to respect this mutation order.

Pattern-name prefix matching in `partial_vectors_supported_p` is string-based, so semantic drift in naming conventions could silently desynchronize feature detection from real partial-vector support.

The binary-search lookup requires `patterns` to stay sorted by the same packed key used at runtime; any future change to `sort_num` semantics would break handler lookup if not kept consistent.

## Test/build signals
Success produces two generated files containing:

- A dense optab enum and count macros in the header.
- Static pattern tables and initialization logic in the source.

Build-time verification is implicit: the emitted code must compile against backend headers and generated `HAVE_*`/`CODE_FOR_*` symbols. Runtime-facing signals include successful lookup through `raw_optab_handler`, sane enable/disable toggling through `swap_optab_enable`, and correct libcall table contents for conversion and normal optabs.

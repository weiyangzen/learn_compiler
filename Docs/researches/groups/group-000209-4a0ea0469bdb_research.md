## `sources/binutils-gdb/gas/ecoff.c`
- Purpose: full ECOFF debug-info implementation for GAS when `ECOFF_DEBUGGING` is enabled. It parses ECOFF/COFF/stabs directives, tracks per-file/per-procedure debug state, and serializes local symbols, aux entries, line tables, PDRs, and FDRs into the ECOFF binary layout.
- Important symbols/configuration: `efdr_t` is the per-source-file accumulator; `localsym_t`, `proc_t`, `aux_t`, `tag_t`, `type_info_t`, and `lineno_list_t` model the debug graph. `map_coff_types`, `map_coff_storage`, and `map_coff_sym_type` translate COFF encodings into ECOFF enums. `PAGE_SIZE`, `MAX_CLUSTER_PAGES`, and the custom `varray_t`/page allocator dominate storage behavior.
- Dependencies: relies on GAS core state (`symbolS`, `fragS`, sections, listing hooks, parser helpers), COFF/ECOFF ABI structs and swap hooks (`FDR`, `PDR`, `EXTR`, `HDRR`, `AUXU`, `struct ecoff_debug_swap`), BFD section/VMA helpers, and string hash helpers (`str_htab_create`, `str_hash_find/insert`).
- Integration role: object-format glue. Front-end hooks like `ecoff_read_begin_hook`, `ecoff_symbol_new_hook`, directive handlers (`ecoff_directive_*`), and `ecoff_stab` collect info during parsing; `ecoff_build_debug` emits the final packed debug blob and `ecoff_setup_ext` hands external-symbol debug state to the backend.
- Risks: highly stateful globals (`cur_file_ptr`, `cur_proc_ptr`, tag stacks, pending `.loc`s) make ordering bugs easy. File merging is intentionally crippled when line info exists (`fMerge = 0`). String storage hard-fails when a string reaches page size. Type hashing is subtle and disabled for many cases. The line-table encoder and function/block end patching depend on exact symbol sequencing.
- Study notes: start with `ecoff_build_debug`, then read backwards through `ecoff_build_symbols`, `ecoff_build_aux`, `add_ecoff_symbol`, `add_aux_sym_tir`, and `add_file`. The directive handlers mostly just populate `coff_*` temporaries or current-file/proc state; the real semantics land in `add_ecoff_symbol` and the final build pass.

## `sources/binutils-gdb/gas/ecoff.h`
- Purpose: public GAS-side interface for ECOFF debugging support.
- Important symbols/configuration: almost everything is gated by `#ifdef ECOFF_DEBUGGING`; only `ecoff_generate_asm_lineno` is always declared. `ecoff_debugging_seen` is the global “any ECOFF info observed” flag.
- Dependencies: includes `coff/sym.h` and `coff/ecoff.h` for symbol/debug ABI types, and exposes hooks using GAS types like `symbolS` and `fragS`.
- Integration role: defines the object-format hook surface used by the assembler core and target backends: startup hooks, symbol hooks, directive handlers, stab ingestion, line-fixup, GP prologue update, and final debug emission via `ecoff_build_debug`.
- Risks: the API exposes many low-level entry points but not the invariants between them; callers must honor ordering such as `.file`/`.ent` state and symbol lifecycle.
- Study notes: read this as the index for `ecoff.c`; the function groups mirror the implementation structure closely.

## `sources/binutils-gdb/gas/ehopt.c`
- Purpose: late-stage optimizer for GCC-generated `.eh_frame`/`.debug_frame` data, mainly shrinking `DW_CFA_advance_loc4` encodings when final PC deltas are small.
- Important symbols/configuration: `struct cie_info` caches CIE code-alignment and augmentation facts; `struct frame_data` and `enum frame_state` implement a streaming recognizer over emitted FDE/CIE fields. `check_eh_frame` is the interception point, and `eh_frame_estimate_size_before_relax` / `eh_frame_relax_frag` / `eh_frame_convert_frag` implement the `rs_cfa` relaxation lifecycle.
- Dependencies: uses GAS frag machinery (`frag_var`, `frag_grow`, `fragS`), section/frag chains from `subsegs.h`, and DWARF constants from `dwarf2.h`. It also depends on target hooks like `md_number_to_chars` and optional `md_allow_eh_opt`.
- Integration role: sits between expression emission and final relaxation. It recognizes known frame-record layouts while assembly is emitted, converts optimizable cases into special frags, then resolves them after symbol values stabilize.
- Risks: intentionally brittle. The parser assumes a very specific CIE/FDE field order, version 1 CIEs, limited augmentation handling, and only a few expression forms. If compiler emission changes, optimization silently stops or falls into `state_error`.
- Study notes: the core path is `check_eh_frame` state transitions plus `get_cie_info`. The later relax/convert helpers are straightforward once you understand `fr_subtype` packing: high bits carry code alignment, low 3 bits carry chosen payload size.

## `sources/binutils-gdb/gas/emul-target.h`
- Purpose: macro-driven template that instantiates one `struct emulation` object with target-specific or default fields.
- Important symbols/configuration: default macro fallbacks set `emul_init` to `common_emul_init`, local-label policies to `0`, `leading_underscore`/`default_endian` to sentinel `2`, and `fake_label_name` to `0`. The emitted symbol is `emul_struct_name`.
- Dependencies: assumes `struct emulation` from `emul.h` and target-provided macros like `emul_name`, `emul_format`, and optionally overrides for the defaulted macros.
- Integration role: build-time code generation pattern for GAS emulation descriptors; target backends include it with different macro definitions to produce concrete emulation instances.
- Risks: semantics are hidden in preprocessor setup. Wrong macro definitions create subtly malformed emulation descriptors at compile time rather than runtime.
- Study notes: this file is tiny; the interesting behavior lives in whoever defines `emul_*` before inclusion.

## `sources/binutils-gdb/gas/emul.h`
- Purpose: defines the file-format emulation descriptor used by GAS.
- Important symbols/configuration: `struct emulation` carries the emulation name, init callback, label syntax flags, underscore/endian policies, fake-label name, and `format_ops` pointer. `this_emulation` is the active global.
- Dependencies: depends on `struct format_ops` being defined elsewhere and declares several concrete emulations (`mipsbelf`, `mipslelf`, `mipself`, `crisaout`, `criself`) plus `common_emul_init`.
- Integration role: central abstraction for format-specific frontend behavior chosen by GAS at startup.
- Risks: small bitfields (`leading_underscore`, `default_endian`) encode policy compactly but opaquely; consumers must know the sentinel meanings.
- Study notes: pair this with `emul-target.h` to see how concrete emulations are built.

## `sources/binutils-gdb/gas/expr.c`
- Purpose: GAS’s general expression parser/evaluator. It tokenizes literals and symbols, parses unary/binary operators with configurable precedence, builds deferred symbolic expressions, and partially resolves them when possible.
- Important symbols/configuration: `make_expr_symbol` wraps nontrivial expressions in synthetic symbols in `expr_section`; `expr_symbol_where` preserves source locations for those synthetic symbols. `generic_bignum` and `generic_floating_point_number` are shared scratch storage for large integers and floats. `operand`, `expr`, and `resolve_expression` are the core pipeline. `literal_prefix_dollar_hex`, `expr_set_precedence`, and many `md_*` hooks make behavior target- and mode-dependent.
- Dependencies: deeply tied to GAS core lexer/parser globals (`input_line_pointer`, sections, fragments, symbols) plus target hooks such as `md_operator`, `md_operand`, `md_parse_name`, `md_optimize_expr`, and local-label helpers. It uses `safe-ctype.h` and symbol-resolution helpers heavily.
- Integration role: foundational parser used by directives, fixup creation, reloc expressions, current-location handling, and synthetic helper symbols like `.startof.` / `.sizeof.`.
- Risks: lots of mutable global/shared state. `generic_bignum`/float buffers are overwritten by subsequent parses. Parsing behavior changes under MRI mode, local-label modes, and target hooks. `get_symbol_name` mutates the input buffer in place. Deferred vs eager evaluation (`expr_mode`) materially changes symbol cloning and reduction.
- Study notes: trace `operand` first to understand literal/name handling, then `expr` for precedence and algebraic simplifications, then `resolve_expression` for post-parse folding rules. The enum/operator contract must match `expr.h`.

## `sources/binutils-gdb/gas/expr.h`
- Purpose: type and API definition for GAS expressions.
- Important symbols/configuration: `operatorT` enumerates every expression form, including parser operators and machine-dependent operator slots `O_md1..O_md32`. `expressionS` stores up to two symbols, one numeric addend, expression kind, unsigned/extrabit metadata, and a machine-dependent field `X_md`. `expr_mode` controls normal, deferred, and eager evaluation.
- Dependencies: relies on GAS scalar types (`offsetT`, `segT`, `symbolS`, floating/bignum types). Comments explicitly require `operatorT` ordering to stay synchronized with `op_rank` in `expr.c`.
- Integration role: shared contract between parser, emitters, reloc code, and target backends that inspect or construct expressions.
- Risks: `X_unsigned` is documented as not being set reliably in all cases. The enum-to-parser-table lockstep is fragile. `O_big` values depend on external scratch buffers rather than self-contained storage.
- Study notes: read the comments around `O_big`, `X_extrabit`, and `expr_mode`; they explain many non-obvious behaviors in `expr.c`.

## `sources/binutils-gdb/gas/flonum-copy.c`
- Purpose: copies one `FLONUM_TYPE` into another, truncating or zero-extending to fit the destination storage window.
- Important symbols/configuration: `flonum_copy` preserves sign, handles the zero-value convention (`leader < low`), and either copies fully or drops low-order littlenums while adjusting exponent.
- Dependencies: includes `as.h`, so it depends on GAS’s `FLONUM_TYPE` and `LITTLENUM_TYPE` definitions plus contiguous littlenum storage.
- Integration role: utility routine for floating-point normalization/conversion paths that need to move flonums between differently sized buffers.
- Risks: truncation is lossy and there is no rounding policy beyond raw chopping. The code assumes no gaps in packed littlenum arrays.
- Study notes: the key invariant is that exponent compensates when low-order words are discarded from the copied representation.

## `sources/binutils-gdb/gas/flonum-konst.c`
- Purpose: provides precomputed flonum constants for powers of ten, used by decimal floating-point parsing/conversion code.
- Important symbols/configuration: `table_size_of_flonum_powers_of_ten`, `flonum_negative_powers_of_ten[]`, and `flonum_positive_powers_of_ten[]` are the public artifacts. Each entry is a `FLONUM_TYPE` built over static `LITTLENUM_TYPE` arrays like `minus_7`, `plus_10`, etc.
- Dependencies: uses `flonum.h` and `ansidecl.h`; no GAS parser/runtime state here.
- Integration role: data table backing higher-level decimal exponent scaling. The comments indicate these constants represent `10^(2^-X)`-style building blocks in base `2^16`.
- Risks: the file itself warns low-order bits may be wrong and that the values came from a suspect script. It also uses the `X` macro to cast away `const` qualifier differences for table initialization.
- Study notes: this is reference data, not logic. The comments are more important than the code for understanding intended semantics.

## `sources/binutils-gdb/gas/flonum-mult.c`
- Purpose: multiplies two `FLONUM_TYPE` values using schoolbook littlenum multiplication into a caller-provided product buffer.
- Important symbols/configuration: `flonum_multip` computes sign, combines exponents, iterates over convolution diagonals (`N`, `A`, `B`), tracks carry in base `2^LITTLENUM_NUMBER_OF_BITS`, and shifts/truncates when the product buffer cannot hold the full result.
- Dependencies: depends on `flonum.h` definitions and assumes `a`, `b`, and `product` buffers do not overlap.
- Integration role: core arithmetic primitive for GAS’s software flonum support.
- Risks: O(n²) algorithm, no alias protection, and limited error signaling (`product->sign = 0` on bad sign input). When the destination is too short, the function truncates and adjusts exponent rather than rounding carefully.
- Study notes: focus on `extra_product_positions` and the final carry handling; that is where size-limited destination behavior is encoded.

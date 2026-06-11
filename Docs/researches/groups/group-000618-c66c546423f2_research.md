## `sources/binutils-gdb/sim/igen/lf.c`
- Purpose: implements `lf`, a line-numbered/indented output wrapper used by `igen` generators to emit C/header/text files with optional source references and boilerplate.
- Key symbols: `lf_open` writes to `stdout` for `"-"` or to `name.tmp`; `lf_close` does content comparison before `rename`; `lf_putchr`/`lf_putstr`/`lf_printf` maintain indentation and `line_nr`; `lf_print__external_ref` emits either `#line` or comment references; `lf_print__file_start`/`finish` generate header-guard style wrappers.
- Dependencies/integration: depends on `misc.h` for `ZALLOC`, `ASSERT`, `ERROR`, `filter_filename`; used by table/debug code and likely all code generators listed in `sim/igen/local.mk`.
- Risks: `lf_printf` uses fixed `char buf[1024]` plus `vsprintf`; `lf_putint` negates signed ints and can overflow on `INT_MIN`; `lf_close` allocates comparison buffers without freeing them and returns early for `stdout` without freeing `lf`; `lf_print__file_start` and `lf_print__file_finish` use slightly inconsistent guard text formatting.
- Study notes: this file is effectively the shared emitter abstraction for generated artifacts; understanding `references`, `type`, and indentation state explains most output formatting behavior across `igen`.

## `sources/binutils-gdb/sim/igen/lf.h`
- Purpose: public API for the `lf` output abstraction.
- Key symbols/config: opaque `lf`; `lf_file_type` (`lf_is_h`, `lf_is_c`, `lf_is_text`); `lf_file_references` (`lf_include_references`, `lf_omit_references`); printing helpers for boilerplate, file guards, references, and function-type formatting.
- Dependencies/integration: includes `ansidecl.h` for printf attributes and `misc.h` for `line_ref`; consumers only need this header, not `struct _lf`.
- Risks/study notes: the API exposes generator-specific helpers, so this is not a generic stream layer; the presence of `lf_is_text` in the enum but few text-specific code paths in `lf.c` suggests some operations are only valid for C/header outputs.

## `sources/binutils-gdb/sim/igen/local.mk`
- Purpose: build rules for the `igen` generator and its helper tools.
- Key configuration: builds `%D%/libigen.a` from generator sources including `lf.c`, `misc.c`, `table.c`; builds `igen` as a build-host tool via `*_FOR_BUILD` variables; disables ASan leak detection during `igen` execution with `ASAN_OPTIONS=detect_leaks=0`.
- Dependencies/integration: `igen` is treated as build-time-only, not target runtime code; extra standalone developer tools (`filter`, `gen`, `ld-cache`, `ld-decode`, `ld-insn`, `table`) are linked from the same library.
- Risks/study notes: the explicit ASan leak suppression confirms known leakiness in `igen`; custom archive/link rules mean this subtree intentionally bypasses some default Automake target-tool assumptions.

## `sources/binutils-gdb/sim/igen/misc.c`
- Purpose: low-level utility layer for diagnostics, zero-initialized allocation, string-to-integer conversion, and name-map lookups.
- Key symbols: `error`/`warning`/`notify` print diagnostics with optional `line_ref`; `zalloc` wraps `malloc`+`memset`; `a2i` parses booleans and numeric strings with base autodetection; `target_a2i`/`i2target` remap bit numbering; `name2i`/`i2name` implement table-driven enum lookup.
- Dependencies/integration: paired with macros in `misc.h`; likely shared by all `igen` parsing/generation modules.
- Risks: `a2i` accepts partial parses silently and has no overflow/error reporting; leading `0` implies octal unless `0x`/`0b`; `name2i` stops at first matching comma-separated name and depends on sentinel map entries for defaults.
- Study notes: this is the common “unsafe but simple” substrate for generator code; behavior of numeric parsing and diagnostics should be assumed by higher-level table/decode generators.

## `sources/binutils-gdb/sim/igen/misc.h`
- Purpose: shared declarations/macros for the `igen` utility layer.
- Key symbols/config: instruction-size constants, `line_ref`, `error_func`, `ERROR`/`ASSERT` macros that inject filtered filename and line number, `ZALLOC`/`NZALLOC`, `name_map`, conversion helpers.
- Dependencies/integration: pulls in `filter_host.h` for `filter_filename`; all `igen` sources include this for assertions, allocation, and line-tracking.
- Risks/study notes: `ERROR`/`ASSERT` terminate via `error`; code using them is not recovery-oriented. `default_insn_bit_size`/`max_insn_bit_size` are shared policy constants for generator code, not target runtime definitions.

## `sources/binutils-gdb/sim/igen/table.c`
- Purpose: parses `igen` table files into `table_entry` records, supporting colon-separated records, tab/code blocks, include stacking, and CPP-style line remapping.
- Key symbols: `table_push` loads entire files into memory and chains nested includes via `open_table.parent`; `table_read` is the core parser; `table_print_code` re-emits code entries while rewriting `{bit:field}` syntax to underscore-delimited identifiers; debug helpers dump parsed entries.
- Dependencies/integration: uses `misc` for allocation/assertions/diagnostics and `lf` for output; exported API declared in `table.h`.
- Risks: parser is destructive and mutates the loaded buffer in place; memory ownership is loose and apparently never freed; parsing is sensitive to exact newline/indent conventions; several checks use `'0'` where `'\0'` was likely intended, so malformed-input handling merits scrutiny.
- Study notes: this file is central to understanding how `igen` consumes architecture description tables; focus on the three entry modes in `table_read` and how `pseudo_line` tracks remapped diagnostics.

## `sources/binutils-gdb/sim/igen/table.h`
- Purpose: public interface and grammar notes for the table parser.
- Key symbols/config: opaque `table`; `table_entry_type` (`table_colon_entry`, `table_code_entry`); `table_entry` with `file`, `line`, `nr_fields`, `field`; `table_include` search list; parser and debug function declarations.
- Dependencies/integration: relies on `line_ref` and `lf`; comments document the accepted source grammar, especially code blocks and `# <line> "<file>"` directives.
- Risks/study notes: header promises `table_expand_field`, but that implementation is not visible in the provided subset; consumers should treat parsed fields as pointers into mutable parser-owned storage, not stable copies.

## `sources/binutils-gdb/sim/iq2000/arch.c`
- Purpose: exposes the machine list for the IQ2000 simulator family.
- Key symbols: `iq2000_sim_machs[]` contains `&iq2000_mach` only when `HAVE_CPU_IQ2000BF` is defined, terminated by `0`.
- Dependencies/integration: depends on `sim-main.h`, `bfd.h`, and the generated `iq2000_mach` object from `model.c`; likely consumed by simulator registration code.
- Risks/study notes: tiny generated glue file; architecture availability is compile-time gated by `HAVE_CPU_IQ2000BF`.

## `sources/binutils-gdb/sim/iq2000/arch.h`
- Purpose: generated architecture-wide constants and enums for IQ2000.
- Key symbols/config: declares big-endian target (`TARGET_BIG_ENDIAN 1`), width aliases (`WI`, `UWI`, `AI`, `IAI`), `MODEL_TYPE` with only `MODEL_IQ2000`, and `UNIT_TYPE` with one execution unit.
- Dependencies/integration: foundational generated header used by CPU/model/decode layers to agree on widths and model/unit numbering.
- Risks/study notes: highly declarative; the single-model/single-unit setup explains why later timing/model code is repetitive and simple.

## `sources/binutils-gdb/sim/iq2000/cpu.c`
- Purpose: generated register accessor wrappers for the `iq2000bf` CPU family.
- Key symbols: `iq2000bf_h_pc_get/set` and `iq2000bf_h_gr_get/set` delegate to macros from `cpu.h`.
- Dependencies/integration: includes `sim-main.h` and `cgen-ops.h`; these wrappers are installed into simulator hooks in `iq2000.c`/`model.c`.
- Risks/study notes: behavior is defined mostly by `cpu.h` macros, especially register zero semantics and PC masking.

## `sources/binutils-gdb/sim/iq2000/cpu.h`
- Purpose: generated CPU-family definition for `iq2000bf`, including hardware state, argument-buffer layouts, and instruction-field extraction macros.
- Key symbols/config: `IQ2000BF_CPU_DATA` stores `h_pc` and `h_gr[32]`; `GET_H_GR` hardwires register 0 reads to zero and `SET_H_GR` ignores writes to it; `union sem_fields`/`struct argbuf` define decoded operand storage; large `EXTRACT_IFMT_*` macros describe bitfield extraction and branch/jump target computation.
- Dependencies/integration: depends on `cgen-engine.h`; used by decoder, semantics, model, and main loop generation.
- Risks: heavy macro generation makes aliasing of semantic formats easy to miss; branch offsets/jump targets are precomputed during extraction, so semantics depend on these exact formulas; width/endianness assumptions come from CGEN types and arch config.
- Study notes: this header is the ABI contract between decode, semantics, profiling, and execution loops. Start with `IQ2000BF_CPU_DATA`, `argbuf`, and a few `EXTRACT_IFMT_*` macros.

## `sources/binutils-gdb/sim/iq2000/cpuall.h`
- Purpose: umbrella header selecting generated CPU/decode/engine headers for requested IQ2000 CPU variants.
- Key symbols/config: conditional includes for `WANT_CPU_IQ2000BF` and `WANT_CPU_IQ10BF`; fallback definitions of `struct argbuf` and `struct scache` when `WANT_CPU` is not set; declares `extern const SIM_MACH iq2000_mach`.
- Dependencies/integration: provides a common inclusion point across simulator code regardless of whether a concrete CPU family is being compiled.
- Risks/study notes: `IQ10BF` support is referenced here but not visible elsewhere in the provided subset, so only `IQ2000BF` is substantiated by the visible code.

## `sources/binutils-gdb/sim/iq2000/decode.c`
- Purpose: generated instruction decoder for `iq2000bf`, mapping raw instruction words to `IDESC` entries and filling `ARGBUF` operand fields.
- Key symbols: `iq2000bf_insn_sem[]` maps ISA instructions to internal instruction numbers and semantic formats; `iq2000bf_init_idesc_table` initializes static `iq2000bf_insn_data`; `iq2000bf_decode` is a large switch tree on opcode/subopcode bits, followed by `extract_sfmt_*` blocks that write operands into `abuf->fields`.
- Dependencies/integration: depends on `sim-main.h`, `sim-assert.h`, `cgen-mem.h`, `cgen-ops.h`, plus types/macros from generated headers; feeds the execution engine and profiling/model code.
- Risks: decoder is table-generated and branchy but intentionally static; semantic formats frequently share backing structs (`sfmt_mrgb`, `sfmt_ram`, `sfmt_bbi`, etc.), so field naming must match consumers exactly; unrecognized patterns fall back to `X_INVALID`.
- Study notes: read this in two passes: first the `insn_sem` table for supported ISA coverage, then the main `switch` and the matching `extract_sfmt_*` blocks for operand packing.

## `sources/binutils-gdb/sim/iq2000/decode.h`
- Purpose: public declarations for the generated decoder and IQ2000BF instruction/semantic-format enums.
- Key symbols/config: `iq2000bf_decode`, `iq2000bf_init_idesc_table`, semantic init hooks, exhaustive `IQ2000BF_INSN_TYPE` enum, `IQ2000BF_SFMT_TYPE` enum, and model/profiling callback declarations.
- Dependencies/integration: shared by engine, semantics, model, and simulator setup code to agree on instruction numbering and format IDs.
- Risks/study notes: instruction enum order is ABI-like within generated simulator components because tables index by these values.

## `sources/binutils-gdb/sim/iq2000/iq2000.c`
- Purpose: hand-written IQ2000 simulator support layer around the generated core: syscalls, traps, register access, and CPU-specific hooks.
- Key symbols: `do_syscall` handles a small newlib syscall subset via GPR conventions; `do_break` and `sim_engine_invalid_insn` halt with simulator signals; `get_h_pc`/`set_h_pc` manage PC with `IQ2000_INSN_MASK`; `iq2000bf_fetch_register`/`store_register` provide debugger/register file access.
- Dependencies/integration: depends on simulator runtime (`sim-main.h`, `sim-signal.h`, `cgen-*`, `target-newlib-syscall.h`) and generated register wrappers from `cpu.h`; these hooks are wired into `model.c`.
- Risks: syscall coverage is partial and default-fails with `-1`; `fetch_str` reads until a zero byte without explicit bounds checking; register numbers are hardcoded (`GPR0_REGNUM`, `PC_REGNUM`) and assume 32-bit transfers.
- Study notes: this is the main non-generated behavior file for the target. It is the best place to inspect host/target boundary behavior.

## `sources/binutils-gdb/sim/iq2000/local.mk`
- Purpose: Automake fragment for building the IQ2000 simulator archive, runner, and generated sources.
- Key configuration: `libsim.a` aggregates common sim objects plus generated `arch.o`, `cpu.o`, `decode.o`, `sem.o`, `model.o`, and generated main-loop files; `stamp-mloop` invokes `$(CGEN_GEN_MLOOP)` with `-mono -fast -pbb -switch sem-switch.c -cpu iq2000bf`; `cgen-arch` and `cgen-cpu-decode` regenerate checked-in generated sources when CGEN maintenance is enabled.
- Dependencies/integration: tightly couples this target to CGEN-generated artifacts and simulator common infrastructure; `run` links `nrun.o` against `libsim.a`.
- Risks/study notes: generated files are source-controlled outputs, not purely build-dir temporaries; dependency tracking explicitly lists generated headers to keep Automake honest.

## `sources/binutils-gdb/sim/iq2000/mloop.in`
- Purpose: shell-template source for generating the simulator main execution loop (`mloop.c`) and engine header.
- Key symbols/config: `support` emits inline `extract` and `execute` helpers; `extract-simple/scache/pbb` define instruction fetch/decode paths; `full-exec-*` and `fast-exec-*` either include `sem-switch.c` or call `execute`; PBB mode handles CTI detection, delay slots, and likely-branch behavior.
- Dependencies/integration: parameterized with `@cpu@`; consumed by `genmloop.sh` via `local.mk`; interacts with CGEN macros like `SEM_SKIP_COMPILE`, `CGEN_TRACE_*`, `PROFILE_MODEL_P`.
- Risks: template logic assumes generated semantics and delay-slot attributes are coherent; branch-likely delay-slot handling is subtle and encoded in generator text rather than C source users usually read.
- Study notes: this file explains runtime control flow better than the generated output; focus on `extract`, `execute`, and the PBB branch/delay-slot handling.

## `sources/binutils-gdb/sim/iq2000/model.c`
- Purpose: generated profiling/model support for `iq2000bf`, plus machine registration and CPU initialization.
- Key symbols: under `WITH_PROFILE_MODEL_P`, one `model_iq2000_*` function per instruction computes cycles by calling `iq2000bf_model_iq2000_u_exec`; `iq2000_timing[]` binds instruction IDs to model handlers and unit timing; `iq2000_model_init`, `iq2000_init_cpu`, and `iq2000_mach` register hooks, engine functions, instruction metadata access, and machine properties.
- Dependencies/integration: depends on `sim-main.h`, generated enums/types, and hand-written helpers from `iq2000.c`; `iq2000_mach` is referenced by `arch.c`.
- Risks: profiling model is intentionally simplistic, with nearly every instruction mapped to the same single execution unit and latency; much of the complexity is boilerplate generation, so semantic correctness lives elsewhere.
- Study notes: split this file mentally into two halves: profiling/timing tables and machine/bootstrap registration. The latter is the key integration point for the whole simulator target.

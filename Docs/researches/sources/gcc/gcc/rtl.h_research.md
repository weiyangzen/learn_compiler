# Research: sources/gcc/gcc/rtl.h

## Purpose

`sources/gcc/gcc/rtl.h` is the central public interface for GCC's Register Transfer Language (RTL) object model. It defines the core `rtx_code` taxonomy, the physical layout of `rtx_def`, typed subclasses for instruction-like nodes, attribute payloads for memory and registers, and the accessor/checking macros that most RTL passes use instead of touching storage directly. In practice, this header is the contract between RTL producers (`emit-rtl.cc`, generated recognizers, expansion code) and RTL consumers (`rtlanal.cc`, `jump.cc`, `simplify-rtx.cc`, register allocation, scheduling, alias analysis, debug info, and final emission).

The file is not limited to raw data definitions. It also exposes a large amount of inline policy: how to classify RTL nodes, how to interpret overloaded flag bits on different node kinds, how to navigate instruction chains, how to reason about `SUBREG` shape and integer constants, and which helper entry points other compilation stages should call.

## Important APIs and Data Structures

### Core enums and metadata tables

- `enum rtx_code` is generated from `rtl.def` and is the master opcode set for RTL nodes.
- `enum rtx_class` groups codes into categories such as comparisons, arithmetic, unary ops, objects, constants, insns, and autoincrement forms.
- Global metadata arrays such as `rtx_length`, `rtx_name`, `rtx_format`, `rtx_class`, `rtx_code_size`, and `rtx_next` drive generic access and traversal.
- Macros like `GET_RTX_LENGTH`, `GET_RTX_FORMAT`, `GET_RTX_CLASS`, `GET_CODE`, and `GET_MODE` provide the standard lookup layer.

### Canonical RTL object layout

- `union rtunion` is the operand slot type for generic RTL fields. It can hold integers, strings, nested `rtx`, vectors, modes, trees, CFG blocks, CFI nodes, `mem_attrs*`, and other payloads.
- `struct rtx_def` is the base RTL node. It stores:
  - `mode`
  - `code`
  - a shared set of overloaded single-bit flags (`jump`, `call`, `unchanging`, `volatil`, `in_struct`, `used`, `frame_related`, `return_val`)
  - `u2`, a secondary union for code-specific compact metadata such as `insn_uid`, `original_regno`, `symbol_ref_flags`, and const-vector descriptors
  - `u`, the variable payload backing operands and specialized embedded structs
- Specialized wrapper classes add invariants without changing layout:
  - `rtx_expr_list`
  - `rtx_insn_list`
  - `rtx_sequence`
  - `rtx_insn`
  - `rtx_debug_insn`
  - `rtx_nonjump_insn`
  - `rtx_jump_insn`
  - `rtx_call_insn`
  - `rtx_jump_table_data`
  - `rtx_barrier`
  - `rtx_code_label`
  - `rtx_note`
- `is_a_helper` specializations and `as_a`/`safe_as_a` style casts let users recover typed wrappers from raw `rtx`.

### Attribute side tables

- `mem_attrs` captures semantic memory metadata: `expr`, `offset`, `size`, `alias`, `align`, `addrspace`, and knownness bits. The comments state these are hashed and therefore shared/immutable in place.
- `reg_attrs` attaches declaration and offset information to `REG`.
- `reg_info` stores `regno`, `nregs`, and `reg_attrs*`.
- `block_symbol` and `object_block` carry section-anchor and grouped-placement metadata for `SYMBOL_REF`.

### Vector, integer, and subreg support

- `rtvec_def` models variable-length RTL vectors.
- `hwivec_def` and `const_poly_int_def` back `CONST_WIDE_INT` and `CONST_POLY_INT`.
- `subreg_shape` is a compact identity object for `SUBREG` mode/offset triples and is used to query target-dependent simplifiability.
- `address_info` decomposes addresses into segment/base/index/displacement terms for address analysis and rewriting.
- `full_rtx_costs` stores parallel speed and size costs for cost-model queries.

### Accessor and predicate surface

- Generic field access is intentionally macro-driven: `XINT`, `XEXP`, `XVEC`, `XSTR`, `XMODE`, `XTREE`, `XBBDEF`, plus code-specific variants like `XCEXP`.
- With `ENABLE_RTL_CHECKING` or `ENABLE_RTL_FLAG_CHECKING`, accessors validate operand index, operand type, or code class before returning.
- Common predicates and navigation helpers include:
  - `REG_P`, `MEM_P`, `SUBREG_P`, `SYMBOL_REF_P`
  - `INSN_P`, `JUMP_P`, `CALL_P`, `NOTE_P`, `LABEL_P`, `JUMP_TABLE_DATA_P`
  - `COMPARISON_P`, `ARITHMETIC_P`, `BINARY_P`, `OBJECT_P`, `CONSTANT_P`
  - `PREV_INSN`, `NEXT_INSN`, `PATTERN`, `INSN_UID`, `BLOCK_FOR_INSN`, `INSN_LOCATION`
- Important semantic overlays include:
  - `REG_NOTES`, `CALL_INSN_FUNCTION_USAGE`
  - `JUMP_LABEL`, `LABEL_REFS`, `LABEL_KIND`
  - `MEM_ATTRS`, `MEM_ALIAS_SET`, `MEM_EXPR`, `MEM_OFFSET`, `MEM_SIZE`, `MEM_ALIGN`
  - `REG_EXPR`, `REG_OFFSET`
  - `SUBREG_PROMOTED_*` family
  - `SYMBOL_REF_FLAGS` and derived bit tests

### Exported cross-module APIs

The header declares a broad service surface implemented elsewhere, including:

- allocation and copying: `rtx_alloc`, `rtvec_alloc`, `copy_rtx`, `shallow_copy_rtx`
- emission and sequence handling: `emit_insn*`, `emit_jump_insn*`, `emit_call_insn*`, `emit_label*`, `start_sequence`, `end_sequence`
- analysis: `rtx_cost`, `address_cost`, `single_set`, `find_reg_note`, `modified_between_p`, `may_trap_p`, `computed_jump_p`
- transformation and simplification: `simplify_*`, `replace_rtx`, `try_split`, `split_insns`
- address/subreg helpers: `decompose_address`, `update_address`, `subreg_regno_offset`, `subreg_get_info`

## Control Flow

The header encodes a layered usage flow rather than a single runtime algorithm.

1. Front ends and expansion logic create RTL using generators and emission helpers declared here.
2. Created nodes are normalized through `rtx_code`/`machine_mode` plus operand layouts derived from `rtl.def`.
3. Middle-end and backend passes inspect nodes through predicates and checked accessors rather than direct field access.
4. Instruction-bearing RTL participates in doubly-linked chains via `PREV_INSN`/`NEXT_INSN`, while auxiliary list nodes use `EXPR_LIST`, `INSN_LIST`, or `SEQUENCE`.
5. Analyses attach interpretation through notes, flags, alias attributes, register attributes, symbol flags, and debug markers.
6. Optimization and lowering passes call the extern helpers declared in this header to simplify expressions, analyze costs, rewrite addresses, split subregs, and mutate insn streams.
7. Final code generation relies on the same representation contract, especially `PATTERN`, `INSN_CODE`, jump-label relationships, memory attributes, and target-specific symbol/address metadata.

The strongest control-flow pattern in the file is “decode by opcode, then access through format-aware helpers.” Much of GCC’s RTL pipeline depends on that convention remaining stable.

## Dependencies

Direct and conditional includes show the main dependencies:

- always included: `hard-reg-set.h`
- under `GENERATOR_FILE`: `real.h`, `fixed-value.h`, `statistics.h`, `vec.h`, `hash-table.h`, `hash-set.h`, `input.h`, `is-a.h`

Type references reveal additional dependencies supplied transitively from wider GCC headers:

- `tree`, `basic_block`, `section`, `alias_set_type`, `machine_mode`, `scalar_int_mode`, `location_t`, `poly_int64`, `poly_uint16`, `poly_uint64`
- wide-int infrastructure in namespace `wi`
- GC/type-generation annotations via `GTY`
- target hooks and machine macros such as `FIRST_PSEUDO_REGISTER`, `HAVE_PRE_INCREMENT`, `TARGET_SUPPORTS_WIDE_INT`

The file also depends conceptually on generated or companion definitions:

- `rtl.def`
- `reg-notes.def`
- `insn-notes.def`
- generated recognizer and emitter code (`genrecog`, `genemit`)

## Integration Points

`rtl.h` is a hub header and integrates with nearly every RTL-aware backend subsystem.

- `emit-rtl.cc` uses it for allocation, emission, sequence handling, constant/vector construction, and register creation.
- `rtlanal.cc` consumes the accessor contract for pattern analysis, note handling, trapping/volatility queries, and instruction property inspection.
- `jump.cc` relies on label kinds, jump targets, condition helpers, and label reference accounting.
- `simplify-rtx.cc` depends on the representation and on the inline `simplify_context` wrappers exposed here.
- `reginfo.cc`, IRA, and LRA rely on `REGNO`, `REG_NREGS`, `ORIGINAL_REGNO`, hard-register predicates, and `SUBREG` helpers.
- alias and varasm code depend on `MEM_ATTRS`, symbol flags, block/anchor metadata, and constant-pool accessors.
- debug info and var-tracking depend on `DEBUG_INSN`, `VAR_LOCATION`, note kinds, and location/status helpers.
- generated files and generator-mode builds consume the same header with alternate feature gates through `GENERATOR_FILE`.

The header therefore acts as both ABI and policy layer for internal GCC RTL code.

## Risks

### Flag overloading and semantic density

The same one-bit fields in `rtx_def` mean different things for different `rtx_code` values. This is compact, but it is easy to misread or misuse. A transform that copies or interprets flags without respecting code-specific meaning can silently corrupt semantics.

### Shared attribute immutability

`mem_attrs` are explicitly shared and hashed. In-place mutation would create cross-node aliasing bugs, especially in alias analysis, memory dependence reasoning, and address-space handling.

### Macro-heavy unchecked access

In checking builds, helpers validate format and code. In non-checking builds they collapse to direct field access. Bugs can therefore hide in production-style builds or manifest as memory corruption rather than clean assertions.

### Deep coupling across passes

This header exposes many externs and target-sensitive conventions. Changes to operand formats, note usage, symbol bits, or `SUBREG` interpretation have large blast radius across recognizers, schedulers, emitters, and target back ends.

### Mixed generator/non-generator mode

`GENERATOR_FILE` changes available types and some enum accounting. Code that assumes one compilation mode can break table generators or vice versa.

### Subreg and address subtlety

The inline helpers around paradoxical/partial subregs, promoted subregs, and decomposed addresses encode nontrivial invariants. Mistakes here tend to become wrong-code bugs on endianness-sensitive or irregular-register targets.

## Test/Build Signals

- `ENABLE_RTL_CHECKING` and `ENABLE_RTL_FLAG_CHECKING` are strong debug-build signals. They turn many access macros into assertion-heavy validation points.
- `GENERATOR_FILE` is a build-mode signal showing the header must compile both for normal GCC sources and for generator tools.
- The large set of extern declarations tied to files like `emit-rtl.cc`, `rtlanal.cc`, `jump.cc`, `recog.cc`, `simplify-rtx.cc`, and `varasm.cc` shows that link-time integration depends on this header remaining synchronized with many translation units.
- Target feature macros such as `TARGET_SUPPORTS_WIDE_INT` and `HAVE_PRE_INCREMENT` indicate build-time variability and architecture-dependent code paths.
- The presence of generated-definition includes (`rtl.def`, `reg-notes.def`, `insn-notes.def`) signals that successful builds depend on generated metadata and enum ordering staying consistent.
- Comments around shared MEM attributes, note semantics, and label/jump accounting are practical validation signals: tests that stress aliasing, debug info, jump threading, subreg lowering, and target address modes are the most likely to catch regressions rooted in `rtl.h`.

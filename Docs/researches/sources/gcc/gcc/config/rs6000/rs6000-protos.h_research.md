# Research: sources/gcc/gcc/config/rs6000/rs6000-protos.h

## Purpose
`rs6000-protos.h` is the central declaration header for the RS/6000 backend. It defines the callable surface area for RTL expanders, address/prefix helpers, target-specific utility functions, and pass factory entry points. For the files in this work item, it is the contract layer that exposes string/block expansion routines and the two target RTL passes.

## Important APIs/Data Structures
- Block/string expansion entry points declared near the top of the `RTX_CODE` section:
  - `expand_block_clear`
  - `expand_block_move`
  - `expand_block_compare`
  - `expand_strn_compare`
- Instruction/address form modeling:
  - `enum insn_form`
  - `enum non_prefixed_form`
  - `address_to_insn_form`
  - `address_is_non_pfx_d_or_x`
  - `pcrel_opt_valid_mem_p`
  - `reg_to_non_prefixed`
  - `prefixed_load_p`
  - `prefixed_store_p`
  - `prefixed_paddi_p`
  - `rs6000_adjust_insn_length`
- Inline helper:
  - `address_is_prefixed` derives a boolean answer from `address_to_insn_form`, treating prefixed numeric and PC-relative local forms as truly prefixed-only.
- Constant/vector support:
  - `vec_const_128bit_type`
  - `vec_const_128bit_to_bytes`
  - `constant_generates_lxvkq`
  - `constant_generates_xxspltiw`
  - `constant_generates_xxspltidp`
- Pass management declarations:
  - `make_pass_analyze_swaps`
  - `make_pass_pcrel_opt`

## Control Flow
This header mostly defines compile-time interfaces rather than runtime flow, but it still encodes an important control structure:

1. Declarations are partitioned under `#ifdef RTX_CODE` and `#ifdef TREE_CODE`, which limits visibility to the compilation contexts that have the corresponding GCC internal types available.
2. The inline helper `address_is_prefixed` provides the only executable logic in the file; callers can cheaply classify whether an address form requires a prefixed instruction path.
3. Pass factories declared at the end are the handoff points used by pass registration code to instantiate target RTL passes.

## Dependencies
- GCC internal types and macros such as `rtx`, `tree`, `machine_mode`, `HOST_WIDE_INT`, `align_flags`, and `rtl_opt_pass`.
- Preprocessor environment controls (`RTX_CODE`, `TREE_CODE`) determine which parts of the interface are legal in a given translation unit.
- The enums and helper declarations assume alignment with RS/6000 instruction-format logic elsewhere in the backend, especially code that recognizes prefixed vs non-prefixed memory/address forms.

## Integration Points
- `rs6000-string.cc` implements several declarations from this header, notably the block/string expansion entry points.
- `rs6000-pcrel-opt.cc` depends on the address/prefix declarations here, especially `pcrel_opt_valid_mem_p`, and exports its pass factory through this header.
- `rs6000-p8swap.cc` exports `make_pass_analyze_swaps` through this header.
- `rs6000-passes.def` relies on the existence of those pass factories at backend integration time.

## Risks
- This is a high-fanout header: prototype drift here would break many backend translation units at compile time or, worse, silently desynchronize declarations from implementations.
- The `insn_form` and `non_prefixed_form` enums are semantic contracts; if they diverge from recognizer/addressing logic, prefix-selection code can make wrong decisions.
- Conditional declarations under `RTX_CODE` and `TREE_CODE` reduce header pollution, but they also make it easier for interface assumptions to become context-sensitive and brittle.

## Test/Build Signals
- The primary signal is compile-time type checking across the backend; mismatched prototypes or missing declarations should fail the build quickly.
- `address_is_prefixed` embeds a small amount of executable policy directly in the header, so successful compilation also validates that callers can use the prefixed-address classification without another translation-unit dependency.
- The presence of `make_pass_analyze_swaps` and `make_pass_pcrel_opt` here is also a build integration signal: pass registration code will fail if the corresponding implementations are absent or mismatched.

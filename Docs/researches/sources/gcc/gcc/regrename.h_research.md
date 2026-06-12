# Research: sources/gcc/gcc/regrename.h

## Purpose
`regrename.h` declares the data structures and external entry points for GCC's RTL register-renaming subsystem. It is the contract layer between `regrename.cc` and any pass or helper that needs to initialize renaming analysis, inspect chain ids, request operand-level chain data, or drive a targeted register substitution.

## Important APIs/data structures
- `class du_head`
  - Represents one def/use chain for a hard register or hard-register range.
  - Stores linked-list topology (`next_chain`, `first`, `last`, `tied_chain`), the tracked register (`regno`, `nregs`), a unique `id`, and rename-safety metadata.
  - Carries conflict state in two forms:
    - `bitmap_head conflicts` for other tracked chains
    - `HARD_REG_SET hard_conflicts` for overlapping untracked hard registers
  - Tracks call-related constraints with `call_clobber_mask` and `call_abis`.
  - Stores `cannot_rename` and `renamed` flags plus two target-reserved integer fields.
- `struct du_chain`
  - One concrete occurrence in the chain, with `rtx_insn *insn`, the mutable RTL location `rtx *loc`, and operand class `cl`.
- `struct operand_rr_info`
  - Per-operand result of analysis.
  - Holds up to `MAX_REGS_PER_ADDRESS` chain/use pairs, a count, and a `failed` bit when the operand cannot be represented safely.
- `struct insn_rr_info`
  - Wrapper for an operand array, one per instruction when `insn_rr` is enabled.
- `extern vec<insn_rr_info> insn_rr`
  - Global optional storage indexed by insn uid.
- Exported functions:
  - `regrename_init(bool)`
  - `regrename_finish()`
  - `regrename_analyze(bitmap, bool = true)`
  - `regrename_chain_from_id(unsigned int)`
  - `find_rename_reg(...)`
  - `regrename_do_replace(...)`
  - `regrename_find_superclass(...)`

## Control flow
- The header itself has no executable logic, but it defines the lifecycle expected by clients:
  - Call `regrename_init()` to allocate the renamer obstack and optionally grow `insn_rr`.
  - Run `regrename_analyze()` to populate chain state and, if requested, per-insn operand metadata.
  - Use helpers like `regrename_chain_from_id()`, `regrename_find_superclass()`, and `find_rename_reg()` to inspect analysis output or choose replacements.
  - Apply a transformation through `regrename_do_replace()`.
  - Call `regrename_finish()` to release vectors, bitmaps, and obstack storage.
- `du_head::id` is explicitly documented as the stable index into conflict bitmaps, so clients that cache chain identities are expected to canonicalize via `regrename_chain_from_id()` after merges.

## Dependencies
- Uses GCC RTL and register-analysis types without including their definitions directly here: `rtx`, `rtx_insn`, `bitmap_head`, `bitmap`, `HARD_REG_SET`, `reg_class`, and `vec`.
- Depends on address operand capacity via `MAX_REGS_PER_ADDRESS`.
- The bitfield width of `call_abis` depends on `NUM_ABI_IDS`, binding the interface to GCC's function ABI model.

## Integration points
- Included by `regrename.cc` as the implementation interface and by any external code that needs chain-level rename analysis.
- `insn_rr` provides a side channel for passes that want operand-specific register-chain information without rewalking RTL themselves.
- `find_rename_reg()` and `regrename_do_replace()` expose enough surface for custom rename orchestration outside the default `rnreg` pass.
- The target-reserved `target_data_1` and `target_data_2` fields indicate intended extension points for backend-specific logic layered on top of the generic chain model.

## Risks
- The structures expose mutable internals rather than opaque handles. External misuse could desynchronize `id`, conflict bitmaps, linked lists, or rename flags.
- `operand_rr_info` uses fixed-capacity arrays keyed to `MAX_REGS_PER_ADDRESS`; unusual addressing forms that exceed this expectation must be handled by marking the operand as failed rather than extending the structure dynamically.
- The header assumes consumers already honor the required init/analyze/finish lifecycle. Calling query helpers before analysis or after finish would be unsafe.
- `call_abis` is a bitfield sized by `NUM_ABI_IDS`; ABI enumeration growth or mismatch would change layout expectations.

## Test/build signals
- Build signal is primarily type-level: this header must remain consistent with `regrename.cc`, target ABI definitions, and users of `insn_rr`.
- Runtime signal comes from the exported lifecycle: clients that allocate `insn_rr`, inspect operand chains, and successfully apply replacements demonstrate interface compatibility.
- Because the API exposes low-level chain structures, regressions are likely to show up as compiler ICEs or failed RTL validation rather than clean compile-time diagnostics.

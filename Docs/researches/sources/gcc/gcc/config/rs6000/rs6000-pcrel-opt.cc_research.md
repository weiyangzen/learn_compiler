# Research: sources/gcc/gcc/config/rs6000/rs6000-pcrel-opt.cc

## Purpose
`rs6000-pcrel-opt.cc` implements an RS/6000 RTL pass that rewrites a load of an external symbol’s address plus a single dependent load/store into a coordinated `PCREL_OPT` relocation sequence. The goal is not to finish the optimization inside the compiler; it is to annotate eligible instruction pairs so the linker can later collapse them into a single prefixed memory operation when the final linkage conditions allow it.

## Important APIs/Data Structures
- Global bookkeeping:
  - `counters` tracks external-address candidates, optimized loads/stores, adjacent cases, and failures.
  - `pcrel_opt_next_num` generates unique `.Lpcrel<n>` label numbers.
- Core transformation helpers:
  - `pcrel_opt_load`
  - `pcrel_opt_store`
  - `pcrel_opt_address`
  - `pcrel_opt_pass`
- Pass wrapper objects:
  - `pass_data_pcrel_opt`
  - `class pcrel_opt : public rtl_opt_pass`
  - `make_pass_pcrel_opt`
- Key external interfaces used by this file:
  - DF chain queries (`df_single_def`, `DF_REF_CHAIN`, `DF_REF_INSN`)
  - instruction attributes (`get_attr_type`, `get_attr_length`, `get_attr_loads_external_address`)
  - target helpers such as `pcrel_external_address`, `get_mem_base_reg`, and `pcrel_opt_valid_mem_p`
  - generated RTL patterns such as `gen_pcrel_opt_ld_addr`, `gen_pcrel_opt_ld_addr_same_reg`, and the store-side equivalents
- The file encodes several `UNSPEC_PCREL_OPT_*` protocol shapes, separating the “address load” and the later “reloc/use” instruction while tying them together with a unique label number.

## Control Flow
The pass entry point is `pcrel_opt_pass (function *fun)`.

1. It initializes counters and enables DF DU/UD chain analysis plus notes.
2. It scans every basic block, looking for `NONJUMP_INSN_P` instructions that are single sets and whose attributes say they load an external address.
3. Each candidate goes through `pcrel_opt_address`, which performs the structural legality checks:
   - the instruction must define a base register from a PC-relative external address,
   - the definition must have exactly one non-debug use,
   - the use must be a 4-byte non-prefixed load/store,
   - the use must be in the same basic block,
   - there must be no calls, atomics, unsafe intervening loads/stores, or conflicting references to the non-address register between the two instructions.
4. If the use is a load, `pcrel_opt_load` validates the memory form, creates a fresh label number, and rewrites the address and memory instructions into paired `UNSPEC_PCREL_OPT_LD_*` forms. If the destination register is the same as the address register, it uses a dedicated same-register pattern.
5. If the use is a store, `pcrel_opt_store` performs an analogous rewrite using `UNSPEC_PCREL_OPT_ST_*`.
6. After the scan, optional dump output prints candidate and success/failure counters, then the pass removes DF chain problems, processes deferred rescans, and re-analyzes dataflow.

The pass gate is `TARGET_PCREL && TARGET_PCREL_OPT && optimize`.

## Dependencies
- GCC RTL/dataflow infrastructure: `rtl.h`, `df.h`, `tree-pass.h`.
- Backend machine description interfaces: `insn-attr.h`, `insn-codes.h`, recognizer-generated `gen_*` patterns, and attribute queries.
- RS/6000 address classification helpers declared in `rs6000-protos.h`, especially `pcrel_opt_valid_mem_p`.
- The pass assumes the backend and final assembly path understand the emitted `UNSPEC_PCREL_OPT_*` forms and the corresponding relocation output protocol.

## Integration Points
- `rs6000-passes.def` inserts this pass before `pass_sched2`, which matches its need to operate on still-recognizable load/store pairs before late scheduling.
- `rs6000-protos.h` exports `make_pass_pcrel_opt` and also declares adjacent helper APIs such as `pcrel_opt_valid_mem_p`, `prefixed_load_p`, `prefixed_store_p`, `prefixed_paddi_p`, and `output_pcrel_opt_reloc`.
- The optimization is explicitly linker-facing: the pass preserves two instructions in RTL/assembly form but encodes a relocatable contract so the linker can replace the pair with one prefixed load/store plus a `nop` when final symbol placement allows it.

## Risks
- The transformation is constrained by linker and instruction-format rules, so the implementation is intentionally conservative and can miss opportunities.
- The same-basic-block and single-use requirements reduce complexity but also limit optimization reach.
- Correctness depends on exact DF information and accurate target instruction attributes such as type and encoded length.
- The pass refuses to cross calls, atomics, or potentially interfering memory operations, which avoids subtle aliasing issues but can be hard to reason about if attribute classification changes.
- Because the pass mutates two related instructions and depends on deferred rescans, stale DF state would be dangerous if the rescan protocol were broken.

## Test/Build Signals
- `pass_data_pcrel_opt` is an RTL pass with `TODO_df_finish`, so normal GCC pass cleanup is expected after execution.
- The file emits detailed `dump_file` counters for total external-address candidates, successful load/store conversions, adjacent conversions, and failures.
- Numerous `gcc_assert` checks guard instruction shape assumptions and expected address forms.
- There is no standalone test harness in the file; practical validation comes from successful GCC build, RTL dumps showing `pcrel_opt`, and assembly/linker tests that confirm `PCREL_OPT` relocations are emitted only for legal candidates.

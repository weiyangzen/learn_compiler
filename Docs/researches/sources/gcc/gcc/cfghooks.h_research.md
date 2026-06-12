# Research: sources/gcc/gcc/cfghooks.h

## Purpose
`cfghooks.h` defines GCC's representation-agnostic control-flow graph interface. It gives generic CFG and loop code a stable surface for querying, mutating, duplicating, and dumping CFGs while deferring IR-specific details to hook tables for GIMPLE, RTL CFG, and RTL cfglayout modes.

## Important APIs/Data Structures
- `struct profile_record`: pass-level bookkeeping structure for CFG/profile consistency accounting. It tracks weighted time/size plus mismatch counters before and after a pass.
- `typedef int_hash<unsigned short, 0> dependence_hash`: hash key used by duplication support.
- `class copy_bb_data`: optional context passed to block duplication, currently used to remap dependence-info cliques via `dependence_map`.
- `struct cfg_hooks`: the core vtable. It contains:
  - IR identity in `ir`.
  - Debug hooks (`verify_flow_info`, `dump_bb`, `dump_bb_for_graph`, `dump_bb_as_sarif_properties`).
  - Primitive CFG mutation hooks (`create_basic_block`, `redirect_edge_and_branch`, `split_block`, `delete_basic_block`, `merge_blocks`, etc.).
  - Higher-level structural helpers (`split_edge`, `make_forwarder_block`, `force_nonfallthru`, duplication support).
  - Loop-versioning-specific helpers (`cfg_hook_duplicate_loop_body_to_header_edge`, `lv_add_condition_to_bb`, `lv_adjust_loop_header_phi`, `extract_cond_bb_edges`, `flush_pending_stmts`).
  - Profile-accounting hook `account_profile_record`.
- Generic wrapper declarations expose a uniform API independent of IR, including `split_block`, `split_edge`, `duplicate_block`, `copy_bbs`, `predict_edge`, `flow_call_edges_add`, and the loop-versioning helpers.
- Hook table declarations: `gimple_cfg_hooks`, `rtl_cfg_hooks`, `cfg_layout_rtl_cfg_hooks`.

## Control Flow
- The header itself does not implement logic, but it defines the expected dispatch model:
  - A caller selects a hook table via registration functions.
  - Generic wrappers in [`sources/gcc/gcc/cfghooks.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfghooks.cc) call through the active `cfg_hooks` table.
  - IR-specific code implements the hook members.
- Verification is layered:
  - Generic code may call `verify_flow_info`.
  - `checking_verify_flow_info` gates that call on `flag_checking`.
  - The active backend can contribute extra IR-specific validation through the hook.
- Duplication/versioning is intentionally split:
  - Generic clients call `duplicate_block`, `copy_bbs`, or `cfg_hook_duplicate_loop_body_to_header_edge`.
  - Hook implementations handle IR-local cloning or SSA/RTL details that the generic layer cannot model.

## Dependencies
- Includes `predict.h` for branch predictor types embedded in the API.
- References major GCC CFG types (`basic_block`, `edge`, `gimple`, `rtx`, `sbitmap`, `pretty_printer`, `dump_flags_t`) supplied through broader compiler headers.
- Forward-declares SARIF and JSON types for diagnostic dumping without forcing heavier includes here.
- Interacts closely with loop types defined later through `class loop` references.

## Integration Points
- This header is the contract consumed by:
  - Generic CFG wrappers in [`sources/gcc/gcc/cfghooks.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfghooks.cc).
  - Loop discovery/manipulation code in [`sources/gcc/gcc/cfgloop.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloop.cc) and [`sources/gcc/gcc/cfgloopmanip.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloopmanip.cc).
  - Backend-specific GIMPLE and RTL CFG implementations that populate the hook tables.
- The versioning helpers in this interface are a specific bridge between generic loop transforms and IR-specific SSA/RTL condition handling.

## Risks
- `cfg_hooks` is broad and partially optional. Generic callers must know which operations are valid for the current IR or they will trigger hard failures.
- Interface growth is expensive: every new hook requires coherent implementation across multiple CFG modes or careful nullability handling.
- The abstraction is intentionally leaky around duplication/versioning because SSA and RTL semantics differ; misuse of these APIs can produce backend-specific inconsistencies.
- Several APIs have implicit invariants not encoded in signatures, such as edge abnormality restrictions, loop/preheader assumptions, or dominance prerequisites.

## Test/Build Signals
- Compile-time signal: successful backend hook table definitions matching this struct are required to build.
- Runtime signal: `checking_verify_flow_info` lets debug builds/assert-enabled runs validate the contract.
- Diagnostic signal: dumping APIs and profile-record helpers provide the user-visible evidence that an implementation conforms to expected CFG semantics.

# Research: sources/gcc/gcc/cfgloopmanip.h

## Purpose
`cfgloopmanip.h` declares the public transformation surface for GCC's loop-structure rewriting code. It exposes normalization, duplication, profile-scaling, path-removal, and loop-versioning APIs that operate on the loop model defined in [`sources/gcc/gcc/cfgloop.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloop.h).

## Important APIs/Data Structures
- Preheader creation flags:
  - `CP_SIMPLE_PREHEADERS`
  - `CP_FALLTHRU_PREHEADERS`
- Loop-duplication flags used by `duplicate_loop_body_to_header_edge`:
  - `DLTHE_FLAG_UPDATE_FREQ`
  - `DLTHE_RECORD_COPY_NUMBER`
  - `DLTHE_FLAG_COMPLETTE_PEEL`
  - `DLTHE_FLAG_FLAT_PROFILE`
  - `DLTHE_RECORD_HIERARCHICAL_DISCRIMINATOR`
- Core transformation declarations:
  - `remove_path`
  - `place_new_loop`, `add_loop`
  - `scale_loop_frequencies`, `scale_loop_profile`
  - `create_empty_if_region_on_edge`, `create_empty_loop_on_edge`
  - `unloop`, `unloop_loops`
  - `copy_loop_info`, `duplicate_loop`, `duplicate_subloops`, `can_duplicate_loop_p`, `duplicate_loop_body_to_header_edge`
  - `create_preheader`, `create_preheaders`, `force_single_succ_latches`
  - `loop_version`
  - `adjust_loop_info_after_peeling`, `scale_dominated_blocks_in_loop`, `update_loop_exit_probability_scale_dom_bbs`, `update_exit_probability_after_unrolling`
- Simple callback declaration `mfb_keep_just` for forwarder-block creation.

## Control Flow
- This header defines no executable logic, but the API grouping implies the expected transformation workflow:
  - Normalize loop shape with preheaders/simple latches.
  - Duplicate or version loop bodies when performing peeling, unrolling, or guarded specialization.
  - Repair/scale profile information after shape changes.
  - Tear down loop regions with `remove_path` or `unloop` when removing control-flow regions.
- The duplication flags communicate behavioral variants to the implementation, especially around profile treatment and metadata recording.

## Dependencies
- Relies on core CFG/loop types such as `edge`, `basic_block`, `profile_probability`, `profile_count`, `bitmap`, `tree`, `vec<class loop *>`, and `sbitmap`, all supplied by the surrounding GCC headers.
- Is included by [`sources/gcc/gcc/cfgloop.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloop.h), making these manipulation APIs visible wherever loop metadata is consumed.

## Integration Points
- Implemented in [`sources/gcc/gcc/cfgloopmanip.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloopmanip.cc).
- Consumed by loop optimization passes that need to restructure loops after analysis from [`sources/gcc/gcc/cfgloopanal.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloopanal.cc).
- Closely coupled to generic CFG services declared in [`sources/gcc/gcc/cfghooks.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfghooks.h), because many transformations depend on edge splitting, duplication, and branch redirection hooks.

## Risks
- The header exports a large mutating surface with many implicit preconditions, such as requiring loop headers/preheaders to be unique or dominance info to be available.
- The typo-preserving macro `DLTHE_FLAG_COMPLETTE_PEEL` reflects ABI/API stability pressure: even small naming fixes may be source-compatibility sensitive.
- Because `cfgloop.h` includes this file directly, API changes here ripple broadly across the loop optimization subsystem.

## Test/Build Signals
- Build-time signal: any signature mismatch with the implementation in `cfgloopmanip.cc` will fail compilation quickly.
- Runtime signal: callers typically rely on `verify_loop_structure` and `verify_flow_info` after invoking these APIs, so successful checking builds are the main validation path.
- Feature-specific loop-optimization tests exercise these declarations indirectly through peeling, unrolling, versioning, and loop-shape normalization passes.

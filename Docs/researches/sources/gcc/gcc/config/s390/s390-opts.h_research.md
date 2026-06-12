# Research: sources/gcc/gcc/config/s390/s390-opts.h

## Purpose

This header centralizes S/390 target option enums. It gives the backend stable symbolic values for processor selection, indirect-branch mitigation modes, and stack-protector canary sourcing.

## Important APIs/Data Structures

The file defines three enums:

- `enum processor_type`: ordered processor identities from `PROCESSOR_2064_Z900` through `PROCESSOR_9175_Z17`, plus `PROCESSOR_NATIVE` and `PROCESSOR_max`.
- `enum indirect_branch`: policy values for `-mindirect-branch` and `-mfunction-return`, including `keep`, `thunk`, `thunk_inline`, and `thunk_extern`.
- `enum stack_protector_guard`: canary source choices `SP_TLS` and `SP_GLOBAL`.

The comments on `processor_type` are particularly important because they document indexing constraints:

- the order must mirror the `cpu` attribute list in `s390.md`
- the enum values are used as indices into `processor_table` and `processor_flags_table` in `s390.cc`

## Control Flow

There is no runtime logic in this header. The control flow is through option parsing and later dispatch elsewhere:

1. option-processing code stores one of these enum values
2. backend code switches or indexes on the value
3. instruction selection, scheduling, branch hardening, or stack-protector setup use the chosen policy

Because the enum values are used as table indices, declaration order is itself part of the behavioral contract.

## Dependencies

- The file depends on the surrounding option parser and backend code to interpret these enums.
- `processor_type` explicitly depends on synchronized data in `s390.md`, `processor_table`, and `processor_flags_table` in `s390.cc`.
- The indirect-branch enum depends on backend branch-thunk support matching the documented option set.
- The include guard `S390_OPTS_H` indicates it is intended for wide reuse across the target implementation.

## Integration Points

- Command-line option handling stores these enum values.
- Scheduler and code-generation logic consult `processor_type` to choose architecture-specific behavior.
- branch-return hardening logic uses `indirect_branch`.
- stack protector setup uses `stack_protector_guard` to decide whether canaries come from TLS or a global symbol.

This header is therefore a shared ABI between option decoding and target implementation.

## Risks

- `processor_type` is fragile because order matters. Adding a processor in the wrong place or failing to update mirrored tables would create silent misindexing bugs.
- `PROCESSOR_max` is a sentinel. Code that assumes it is a valid processor entry would be wrong.
- The indirect-branch enum encodes user-visible mitigation modes. Divergence between these values and actual option parsing or thunk generation would produce confusing security-option behavior.
- The comments explicitly require coordinated edits with `s390.md` and `s390.cc`; this file is easy to change locally but unsafe to change in isolation.

## Test/Build Signals

- Compile-time array bounds and switch completeness checks in consuming code are partial signals for enum drift.
- Target-option tests around `-march`, `-mtune`, `-mindirect-branch`, `-mfunction-return`, and stack protector options are the main behavioral signals.
- Processor-specific scheduling or feature regressions on newly added architectures would strongly suggest an out-of-sync `processor_type` ordering.
- Security-option tests that verify thunk selection or canary source are relevant for the two smaller enums.

# Research: sources/cmake/Source/cmPolicies.h

- Purpose: Declares CMake’s policy registry, including the full policy table, version/status metadata, and the `PolicyMap` bitset container used to track per-policy settings.
- Important APIs/data structures: The large `CM_FOR_EACH_POLICY_TABLE` macro is the source of truth for policy IDs, docs, introduction versions, and default status; `cmPolicies` defines `PolicyStatus`, `PolicyID`, `WarnCompat`, `ApplyPolicyVersion`, warning/error message helpers, and nested `PolicyMap`.
- Control flow: The header primarily supplies generated enums and declarations; consumers ask for policy IDs, apply a policy version, or query/store per-policy status in `PolicyMap`.
- Dependencies: Uses `std::bitset`, `std::string`, and a forward declaration of `cmMakefile`.
- Integration points: Central to listfile compatibility handling, command implementations gated by policies, and diagnostics explaining OLD/WARN/NEW behavior transitions.
- Risks: The macro table is monolithic and easy to update incorrectly; any change to order or metadata affects enum values, version gating, diagnostics, and removed-policy handling globally.
- Test/build signals: Policy help output, version-application behavior, and enumeration-based regression tests are the main signals that the table and declarations remain synchronized.

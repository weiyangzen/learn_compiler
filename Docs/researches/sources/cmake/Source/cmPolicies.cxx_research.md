# Research: sources/cmake/Source/cmPolicies.cxx

- Purpose: Implements conversion between policy IDs and metadata plus the logic that maps a requested compatibility version onto concrete OLD/WARN/NEW settings in a `cmMakefile`.
- Important APIs/data structures: Helper functions parse IDs, map IDs to string/version/description/status, diagnose ancient policies, read `CMAKE_POLICY_DEFAULT_*`, and populate `cmPolicies::PolicyMap`; public logic centers on the two `ApplyPolicyVersion` overloads and message builders.
- Control flow: `ApplyPolicyVersion` parses version strings or ranges, validates them against the running CMake version, applies `CMAKE_POLICY_VERSION_MINIMUM` overrides, errors on compatibility older than supported thresholds, warns on soon-to-be-removed compat levels, then iterates every policy to set NEW or a default OLD/WARN status while rejecting removed-policy requests.
- Dependencies: Uses `cmMakefile`, `cmStateSnapshot`, `cmVersion`, `cmDiagnostics`, `cmSystemTools`, and the policy macro table from the header.
- Integration points: Called by `cmake_minimum_required`, `cmake_policy`, and any path that needs to initialize policy state for a directory or included file scope.
- Risks: Compatibility thresholds are baked into imperative code, including legacy exceptions for old `install(EXPORT)` generated files; an incorrect change can globally alter configure-time behavior or suppress required fatal errors.
- Test/build signals: Coverage should include malformed versions, min/max ranges, removed-compatibility errors, deprecation warnings, `CMAKE_POLICY_DEFAULT_*` overrides, and `PolicyMap` get/set/defined semantics.

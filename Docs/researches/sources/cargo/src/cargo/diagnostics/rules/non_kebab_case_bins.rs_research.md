# Research: sources/cargo/src/cargo/diagnostics/rules/non_kebab_case_bins.rs

## Purpose
This style lint flags binary targets whose effective names are not kebab-case and offers different remediation paths depending on whether the name is explicit, inferred from `package.name`, or inferred from a file stem.

## Important APIs/Data Structures
- Static `LINT` metadata places the rule in the `STYLE` group.
- `lint_package` normalizes the manifest path then delegates to `lint_package_inner`.
- `lint_package_inner` inspects normalized `[[bin]]` entries and uses `heck::ToKebabCase`.
- `is_default_main` detects the default `src/main.rs` path case.

## Control Flow
The rule iterates normalized binary targets, skips ones with no explicit/inferred name or already-kebab names, and constructs a synthetic primary snippet showing the output executable path under `target/.../name`. It then chooses one of three help strategies: patch an explicit `bin.name`, suggest changing `package.name` and/or adding an explicit `[[bin]]` override for the default-main case, or patch the source file stem when the name is inferred from a non-default path. The first emitted diagnostic carries the shared source note.

## Dependencies
It depends on `Workspace` for target-dir display context, on `Package` manifest/original TOML data, on `heck`, on diagnostics span helpers, and on cargo-util-terminal reporting types.

## Integration Points
The rule reads both normalized and original TOML because normalized target metadata provides the effective bin list while original TOML is needed to locate author-written `[[bin]]` entries for patch generation.

## Risks
This rule has many branches because Cargo can infer binary names in several ways. Any mismatch between normalized target data and original TOML lookup can produce confusing or missing fix suggestions. The synthetic `target/...` snippet is also a UX choice rather than a real file span, so changes to Cargo's build layout may affect how intuitive the diagnostic feels.

## Test/Build Signals
No local tests are present. High-value integration coverage would include explicit `[[bin]]` names, default-main inference, custom `path`, and already-correct kebab-case binaries.

# Research: sources/cargo/crates/cargo-util-schemas/src/restricted_names.rs
## Purpose
- Centralizes validation and sanitization rules for Cargo-facing names such as package names, registry names, feature names, profile names, and path base names.

## Important APIs/data structures
- `NameValidationError` is the public error wrapper.
- Validators include `validate_package_name`, `validate_registry_name`, `validate_name`, `validate_profile_name`, `validate_feature_name`, and `validate_path_base_name`.
- Sanitizers include `sanitize_package_name` and `sanitize_name`.
- Error cases distinguish empty names, invalid characters, reserved profile keywords, and `dep:`-prefixed features.

## Control flow
- `validate_name` enforces Unicode XID start/continue rules plus Cargo-specific allowances like `_` and `-`.
- `validate_package_name` applies `validate_name` to each `::`-separated segment.
- `validate_profile_name` first enforces a limited ASCII-ish character set, then rejects reserved built-in and future-facing Cargo keywords case-insensitively.
- `validate_feature_name` has its own grammar: digits may start names, `/` is forbidden, `dep:` is explicitly blocked, and `+`/`.` are allowed in later positions.
- Sanitizers scan characters, preserve valid segments, replace invalid trailing characters with a placeholder, and fall back to `"package"` if nothing valid remains.

## Dependencies
- Uses `unicode_ident` to match Rust-like identifier categories.
- Uses `thiserror` for detailed diagnostics.

## Integration points
- Manifest validated newtypes and `PackageIdSpec` rely on these rules for user-facing parsing errors.
- Profile and feature name validation protects downstream Cargo logic from invalid table keys that would otherwise deserialize successfully as plain strings.

## Risks
- Validation is policy-heavy and user-visible, so even small character-set changes can be ecosystem breaking.
- Sanitization is lossy by design and should not be mistaken for validation; generated placeholders may collide.
- Feature-name rules intentionally diverge from package/profile rules, so callers must use the right validator for each context.

## Test/build signals
- Unit tests focus on valid and invalid feature-name cases, including unicode edge cases and reserved prefixes.
- Many other validations are not directly unit-tested in this file, so downstream manifest parsing likely provides additional coverage.

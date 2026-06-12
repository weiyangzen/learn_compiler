# Research: sources/cmake/Source/QtDialog/QCMakeSizeType.h

## Purpose
Defines a compatibility alias for the signed index type used by Qt across major versions.

## Important APIs/Data Structures
- `using cm_qsizetype = qsizetype;` for Qt 6+.
- `using cm_qsizetype = int;` for earlier Qt versions.

## Control Flow
Single preprocessor split on `QT_VERSION`.

## Dependencies
- Includes `<QtGlobal>`.

## Integration Points
Used throughout the Qt dialog sources where code wants a signed size/index type without scattering Qt-version conditionals.

## Risks
Low risk, but central: a wrong alias would affect many loops, index conversions, and model helpers.

## Test/Build Signals
Compilation against both Qt 5 and Qt 6 is the primary validation. Its value is mainly in avoiding version-specific warnings or signedness bugs elsewhere.

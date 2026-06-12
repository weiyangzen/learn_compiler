# Research: sources/cmake/Source/cmDiagnostics.h

## Purpose
Defines the core diagnostic taxonomy and action model used to control CMake warnings and errors.

## Important APIs/Data Structures
- Macro table `CM_FOR_EACH_DIAGNOSTIC_TABLE` defines category defaults, parent relationships, names, and preset versions.
- Enums `DiagnosticAction` and `DiagnosticCategory`.
- `DiagnosticCategoryInformation CategoryInfo[]` provides parent/default metadata.
- Conversion APIs: `GetActionString`, `GetCategoryString`, `GetDiagnosticAction`, `GetDiagnosticCategory`.
- `DiagnosticMap` stores one action per category.

## Control Flow
The header encodes the taxonomy declaratively through macros, then expands it into enums and metadata arrays. Consumers can convert between strings and enums and store complete action maps keyed by category index.

## Dependencies
Uses fixed-size arrays, integer types, and `cm::optional`/`cm::string_view`.

## Integration Points
This is the shared definition point for diagnostics across command handling, presets, message emission, and context capture. The preset-version field explicitly connects the table to generated schema logic.

## Risks
The macro table is the single source of truth, so changes must be coordinated with external schema regeneration as noted in the comments. Category ordering is semantically significant because it encodes the tree layout.

## Test/Build Signals
The comments describe an external regeneration requirement, which is a strong maintenance signal. Tests should cover table-driven metadata, parent relationships, and string conversions.

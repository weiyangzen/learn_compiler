# Research: sources/cmake/Templates/MSBuild/FlagTables/v142_Link.json

## Purpose
This file is the Visual Studio 2019 (`v142`) linker flag table. It continues the versioned serialization of linker properties into `link.exe` switch fragments, with expanded platform-target coverage.

## Important APIs/Data Structures
The file is a JSON array with 173 rows across 81 distinct property names, using the same schema as the `v140` and `v141` linker tables. The option surface remains broad: outputs, manifests, CLR behavior, code generation, security hardening, subsystem selection, and platform targeting.

The salient version change in the listed subset is another `TargetMachine` expansion. `v142` adds `MACHINE:ARM64EC` (`MachineARM64EC`) on top of the `ARM64` addition already present in `v141`, bringing the target-machine family to 14 variants including `ARM`, `ARM64`, `ARM64EC`, `X64`, `X86`, and several legacy architectures.

## Control Flow
The file is declarative and expects a consumer to:
1. Parse the JSON array.
2. Resolve candidate rows by property name.
3. Select fixed rows according to enum or boolean values.
4. Attach payloads for user-supplied fields such as file names, library directories, symbol references, and numeric sizes.
5. Preserve flag-specific behavior like case-insensitive matching and special delimiter rules.

The enlarged platform matrix makes table/version selection an important part of the control path: valid target settings depend on which linker flag table is active.

## Dependencies
The JSON is standalone and valid. Runtime dependencies are the same shared flag-table machinery used by the other Link tables, plus upstream generators that emit linker properties compatible with the `v142` symbolic values.

## Integration Points
This table integrates with final-link command generation. The visible integration points include:
- Cross-architecture targeting via `TargetMachine`.
- Binary property shaping via `SubSystem`, `LargeAddressAware`, `LinkDLL`, `DataExecutionPrevention`, and `RandomizedBaseAddress`.
- Packaging/deployment workflows via manifest and Windows metadata related properties.

## Risks
- A consumer that only understands the earlier target-machine set can silently mishandle or reject ARM64EC builds.
- As with earlier Link tables, a large number of path- and list-bearing options means quoting and ordering bugs can produce invalid link commands.
- The file's schema stability can hide important semantic changes unless the consumer compares actual row values, not just property names.

## Test/Build Signals
The file parses as valid JSON and contains 173 rows. Relevant signals include:
- Expanded modern platform coverage via `MACHINE:ARM64EC`.
- Continued presence of security and diagnostic controls, showing the table still governs correctness-sensitive linker behavior.
- Stable breadth of output-path and manifest-related properties, indicating this remains a full linker command-description table rather than a partial overlay.

No executable tests are present. The strongest available validation is successful JSON parsing and coherent version growth in the `TargetMachine` family.

# Research: sources/cmake/Source/cmGraphVizWriter.h

## Purpose
Declares the Graphviz writer used to export CMake target dependency graphs as DOT files. The class specializes `cmLinkItemGraphVisitor` so it can consume an existing link-graph traversal and convert visited items and edges into global and per-target graph artifacts.

## Important APIs/Data Structures
- Visitor overrides:
  - `VisitGraph(...)`
  - `OnItem(...)`
  - `OnDirectLink(...)`
  - `OnIndirectLink(...)`
- Public control methods:
  - `ReadSettings(...)` for options-file ingestion.
  - `Write()` for end-to-end graph generation.
- Internal `Connection` structure and `ConnectionsMap`:
  - Preserve source item, destination item, and an edge style/scope string.
- Output state:
  - `GlobalFileStream`, `PerTargetConnections`, `TargetDependersConnections`, `NodeNames`, and `NextNodeId`.
- Filtering/configuration state:
  - `TargetsToIgnoreRegex`.
  - Boolean toggles controlling which target categories and output modes are enabled.

## Control Flow
The header shows a clear two-pass design. First, the inherited visitor callbacks populate node ids and connection maps during graph traversal. Second, `Write()` and `WritePerTargetConnections()` serialize the accumulated state into one global file plus optional per-target files. The overload pair of `FindAllConnections(...)` indicates recursive transitive expansion with a visited set, and the `DirFunc` template parameter shows the same serialization path is reused for both dependee and depender perspectives.

## Dependencies
- Inherits from `cmLinkItemGraphVisitor`, so it depends on an external traversal mechanism rather than discovering dependencies itself.
- Uses `cmLinkItem` as the graph node identity and `cmStateEnums::TargetType` for filtering by target kind.
- Depends on `cmGeneratedFileStream`, `cmsys::RegularExpression`, and `cmGlobalGenerator`.

## Integration Points
- The constructor takes a `cmGlobalGenerator const*`, which is the primary bridge back into the configured project model for target enumeration, alias lookup, and project-name discovery.
- Settings loading and filtering hooks imply this class is used by user-facing graph export features that honor configurable Graphviz options.
- `ItemNameWithAliases()` exposes an integration point with alias targets, ensuring DOT labels surface both canonical and alias names.

## Risks
- Node identity is keyed by item string names, so collisions or ambiguous naming between different item kinds could affect output labeling.
- The interface mixes traversal callbacks and file-generation responsibilities in one class, which makes misuse possible if callbacks are invoked outside the expected `Write()` lifecycle.
- The boolean configuration surface is broad; future additions need consistent defaults to avoid silently changing graph scope.

## Test/Build Signals
- The presence of explicit edge-style and target-type filtering helpers suggests targeted unit/integration coverage around visibility rules and DOT formatting.
- Since the class owns the output stream directly, construction/destruction order is part of correctness, especially for header/footer symmetry.

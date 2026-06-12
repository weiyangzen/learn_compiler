# Research: sources/cmake/Source/cmGraphVizWriter.cxx

## Purpose
Implements Graphviz `.dot` emission for CMake target dependency graphs. It traverses the project's link-item graph, filters targets according to user settings, writes a global dependency graph, and optionally emits per-target dependee/depender graphs.

## Important APIs/Data Structures
- `Write()`: main driver. It initializes the graph, gathers all generator targets in deterministic order, traverses each as a `cmLinkItem`, and emits optional per-target files.
- `ReadSettings(...)`: loads graph-generation options from a CMake script file by creating a temporary script-mode `cmake`, `cmGlobalGenerator`, `cmMakefile`, and `cmLocalGenerator`.
- `VisitLink(...)`: records only direct links, writes the global edge immediately, and stores connections for per-target expansion.
- `ConnectionsMap`: maps a root `cmLinkItem` to outgoing `Connection` records (`src`, `dst`, `scopeType`).
- `FindAllConnections(...)` and `WritePerTargetConnections(...)`: compute transitive closure for each per-target graph while preventing cycles with a visited set.

## Control Flow
`Write()` starts by writing the global header and legend. It then collects targets from all local generators into a sorted `std::set`, explicitly skipping reserved and internal `__cmake_` targets to keep traversal stable across platforms. Each target is wrapped in a `cmLinkItem` and visited through the inherited visitor API, which eventually triggers `OnItem()` and `OnDirectLink()`.

`OnItem()` allocates a stable node id and writes a node entry unless filtering excludes the item. `OnDirectLink()` funnels into `VisitLink()`, which ignores indirect links entirely for the primary graph, writes the edge to the global stream, and stores the same edge in one or two connection maps used later for per-target outputs. After traversal, `WritePerTargetConnections()` expands each target's direct edges to include indirect dependencies or dependers, writes a dedicated file per root target, and deduplicates node output within that file.

Formatting helpers choose node shapes from target type, label nodes with aliases, escape DOT strings, and sanitize per-target filenames.

## Dependencies
- Graph traversal contract from `cmLinkItemGraphVisitor`.
- Project model access through `cmGlobalGenerator`, `cmLocalGenerator`, `cmGeneratorTarget`, `cmMakefile`, and alias-target state.
- Output and utility helpers: `cmGeneratedFileStream`, `cmSystemTools`, `cmsys::RegularExpression`, `cmList`, and string helpers.

## Integration Points
- Reads graph customization variables such as `GRAPHVIZ_GRAPH_NAME`, `GRAPHVIZ_GRAPH_HEADER`, `GRAPHVIZ_IGNORE_TARGETS`, and multiple `GRAPHVIZ_*` booleans from an options file.
- Depends on `cmLinkItem` carrying both raw external items and actual generator targets, enabling mixed graphs of targets and external libraries.
- Intended to run after target/link information already exists in the global generator.

## Risks
- Indirect links are intentionally dropped from the global graph and reintroduced only in per-target expansion; consumers expecting a full transitive global graph could misread the output.
- Filtering behavior spans regexes, reserved-target checks, imported/external toggles, and target-type toggles, so omissions can be surprising.
- Filename sanitization for per-target outputs removes non-alphanumeric characters, which could cause collisions for unusually named targets.

## Test/Build Signals
- The implementation explicitly sorts traversal order to make output reproducible, which is a strong signal for snapshot/golden tests.
- Regex compilation failures emit stderr diagnostics but do not abort, so tests should cover degraded-but-continuing behavior.
- The destructor writes the closing footer for the global file, meaning incomplete object lifetime management could yield malformed DOT output; integration tests should exercise normal destruction paths.

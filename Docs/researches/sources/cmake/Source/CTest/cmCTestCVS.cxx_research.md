# Research: sources/cmake/Source/CTest/cmCTestCVS.cxx

## Purpose
Implements CVS integration for CTest update handling. It runs `cvs update`, tracks updated/conflicting/local files per directory, queries file revisions from CVS logs, and writes update XML entries.

## Important APIs/Data Structures
- Constructor/destructor are lightweight.
- `UpdateImpl()` assembles and runs the `cvs update` command, including nightly date handling.
- `WriteXMLUpdates()` drives final revision gathering and XML emission.
- `ComputeBranchFlag()` reads `CVS/Tag` to decide which branch to query.
- `LoadRevisions()` runs `cvs log` for a file and parses up to two revisions.
- `WriteXMLDirectory()` emits one `<Directory>` block and per-file entries.
- Nested `UpdateParser` maps CVS update-status letters into `Dirs[path][file] = PathStatus`.
- Nested `LogParser` parses revision, author, date, and message blocks from `cvs log` output.
- `Dirs` groups file statuses by directory.

## Control Flow
`UpdateImpl()` collects user options, defaults to `-dP`, adds a nightly `-D<time> UTC` flag when appropriate, and runs `cvs -z3 update ...`, sending both stdout and stderr through `UpdateParser`. Parsed statuses populate the `Dirs` map.

Later, `WriteXMLUpdates()` iterates directories and calls `WriteXMLDirectory()`. For each file, that method computes the branch flag, loads real or placeholder revisions, pads the revision vector to two entries, and delegates XML entry writing to inherited VC helpers. `LogParser` stops after two revisions because that is all the report path needs.

## Dependencies
- `cmCTestVC` base class for update execution and XML entry helpers.
- `cmXMLWriter` for XML output.
- `cmSystemTools`, `cmsys::ifstream`, and `cmsys::RegularExpression`.
- CTest runtime for nightly model selection and logging.

## Integration Points
- Consumes `CTEST_UPDATE_OPTIONS` / `CTEST_CVS_UPDATE_OPTIONS`.
- Integrates with CTest's source-control dashboard pipeline through inherited `WriteXMLEntry` and path-status enums.
- Reads working-tree metadata directly from CVS administrative files (`CVS/Tag`).

## Risks
- CVS parsing relies on legacy command-line output conventions and administrative file layout.
- The implementation is directory-centric; inconsistent path normalization could create duplicate directory keys.
- Revision gathering runs one `cvs log` per file, which can be slow on large updates.

## Test/Build Signals
Signals include correct parsing of `cvs update` status letters, nightly `-D` flag behavior, branch detection from `CVS/Tag`, and XML output with expected old/new revisions. Regression tests should cover conflicts, local modifications, and branch-tagged checkouts.

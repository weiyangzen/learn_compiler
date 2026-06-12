# Research: sources/gcc/contrib/update-copyright.py

## Purpose
This is GCC's tree-wide copyright normalization tool. It updates source headers to a canonical FSF copyright form while deliberately skipping generated files, imported material, externally owned files, and most non-libstdc++ testsuite content.

## Important APIs/data structures
The major classes are `Errors`, `GenericFilter`, `Copyright`, `CmdLine`, and the GCC-specific subclasses `GCCFilter`, `TestsuiteFilter`, `LibCppFilter`, `LibStdCxxFilter`, `ContribFilter`, `GCCCopyright`, and `GCCCmdLine`. Core internal data includes skip lists for files/directories/extensions, regexes for copyright matching, the recognized-holder map in `Copyright.holders`, and the selected directory set in `CmdLine`.

## Control flow
`GCCCmdLine().main()` parses options like `--this-year` and `--quilt`, resolves target directories, and dispatches recursive tree walks. `Copyright.process_tree` prunes skipped subdirectories, and `process_file` reads each candidate file with guessed encoding, scans lines for copyright notices, optionally stitches continuation lines together, canonicalizes years and holder names, and writes the updated file through a temporary sibling file followed by rename. Errors are accumulated globally; if any are present, changed files are not rewritten.

## Dependencies
The script depends on `os`, `re`, `sys`, `time`, and `subprocess`, plus optional `quilt` integration. It also depends heavily on repository structure because skip logic checks for neighboring `.am`, `.def`, `.tpl`, `.ac`, and similar files to infer generated artifacts.

## Integration points
This script is integrated into GCC maintenance practice rather than the compiler runtime. It knows about major repository partitions such as `gcc`, `libcpp`, `libstdc++-v3`, `contrib`, and `fixincludes`, and encodes policy decisions about which parts are GCC-owned versus imported or externally maintained.

## Risks
The regex-based parser is sophisticated but still heuristic, so unusual formatting or multi-line markup can produce false positives or false errors. Encoding support is limited to `utf8` and `iso8859`, and the global "only write changes if no errors exist" policy means a single problematic file can block updates elsewhere in the same run. Because the skip rules are repository-specific, changes in project layout or ownership conventions require manual maintenance here.

## Test/build signals
The primary signals are the script's stderr error reports and its process exit code. Safe operation also leaves behind no `.tmp` files because `process_file` cleans pre-existing temp siblings and renames atomically when successful; unexpected temp-file residue is a sign of interrupted or failed processing.

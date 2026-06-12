# Research: sources/cmake/Source/cmConvertMSBuildXMLToJSON.py

## Purpose
Converts MSBuild XML rule descriptions into JSON flag tables used by CMake's Visual Studio tooling support. The script can also merge newly generated values with previously emitted JSON so manually preserved flag choices survive regeneration.

## Important APIs And Data Structures
`main()` parses CLI arguments for toolchain name, output directory, overwrite behavior, logging level, and input files. `VSFlags` is the central constants holder for flag names and common combinations. `read_msbuild_xml()` loads one XML document, preprocesses `Argument` references, converts supported property node types (`EnumProperty`, `BoolProperty`, `StringListProperty`, `StringProperty`, `IntProperty`), and stores the results by rule name. `read_msbuild_json()` and `__merge_json_values()` preserve prior output. Conversion helpers like `__convert_enum`, `__convert_bool`, `__convert_string_list`, `__convert_string`, and `__convert_node` build the normalized dictionaries with keys `name`, `switch`, `comment`, `value`, and `flags`.

## Control Flow
`main()` normalizes all input and output paths, processes each XML file into a `values` map, creates the output directory if needed, and then writes one `<toolchain>_<rule>.json` file per rule. If a prior JSON file exists and overwrite is not requested, the script merges previous flags into the current values before writing. XML conversion starts with `__preprocess_arguments()`, which propagates switches into referenced properties and marks them as requiring values. Conversion then walks XML nodes by tag type, normalizes command-line switches, handles reverse switches for booleans, marks string lists as semicolon-appendable when appropriate, filters out entries with no command-line switch, and finally writes sorted JSON output with stable key ordering.

## Dependencies
The script uses `argparse`, `json`, `logging`, `os`, `copy`, `collections.OrderedDict`, and `xml.dom.minidom` (`parse`, `Element`). Path normalization and file I/O are all standard-library based.

## Integration Points
The output schema is shaped to match CMake's `cmIDEFlagTable` concepts, as indicated by the `VSFlags` comments. The script bridges external MSBuild rule metadata into a CMake-consumable JSON representation, and it preserves prior generated files to avoid losing existing flag adjustments.

## Risks
XML handling assumes a `Rule` element exists and does not guard against malformed structure beyond broad exception logging on parse. Several helpers use bare `except`, especially `__find_and_remove_value`, which suppresses detail when matching fails. The script only understands a fixed subset of MSBuild property node kinds, so unsupported elements are silently ignored. Merge logic preserves previous flags when they differ, which favors stability over faithfully reflecting current XML changes.

## Test/Build Signals
Logging provides the main runtime observability: parse failures, missing files, newly added or missing values, and flag mismatches are all reported. Output stability is helped by deterministic key ordering and path normalization, making file-diff based tests practical. Because the script writes plain JSON files, downstream build signals come from whether CMake can consume those generated tables successfully.

# Research: sources/cmake/Modules/FindGettext.cmake

## Purpose
`FindGettext.cmake` discovers the GNU gettext command-line tools and defines convenience commands that turn `.pot` and `.po` translation sources into build-time `.gmo` / install-time `.mo` artifacts.

## Important APIs/Data Structures
Main outputs are `Gettext_FOUND`, `Gettext_VERSION`, `GETTEXT_MSGMERGE_EXECUTABLE`, and `GETTEXT_MSGFMT_EXECUTABLE`. The operational API is a set of CMake commands: `gettext_create_translations`, `gettext_process_pot_file`, and `gettext_process_po_files`. Internal helper `_GETTEXT_GET_UNIQUE_TARGET_NAME` maintains a global counter property to avoid target-name collisions across repeated invocations.

## Control Flow
The module finds `msgmerge` and `msgfmt`, optionally parses the gettext version from `msgmerge --version`, and validates the tool pair with `find_package_handle_standard_args`. After discovery, it defines command factories that create `add_custom_command` pipelines for merging templates, compiling `.po` files to `.gmo`, emitting aggregate custom targets (`translations`, `potfiles`, `pofiles`), and optionally attaching install rules to locale-specific `LC_MESSAGES` destinations.

## Dependencies
The implementation depends on the gettext CLI tools, `FindPackageHandleStandardArgs`, and core CMake command-generation primitives such as `cmake_parse_arguments`, `add_custom_command`, `add_custom_target`, and `install`.

## Integration Points
Projects integrate by calling `find_package(Gettext)` and then invoking one of the generated commands to materialize translation build rules. Runtime library discovery is intentionally out of scope and delegated to `FindIntl`.

## Risks
The module assumes the presence and behavior of `msgmerge` and `msgfmt`, so mismatched tool versions or non-GNU replacements can break the generated rules. Generated `.po` updates in `GETTEXT_PROCESS_POT_FILE` happen in the binary tree, which callers must understand. Target naming is global-state based, so accidental property tampering would cause collisions.

## Test/Build Signals
Positive signals are successful tool discovery, version extraction from `msgmerge`, and creation of aggregate translation targets with expected generated outputs. Build failures usually appear as custom-command execution errors, missing `.po` prerequisites, or absent gettext tools during configuration.

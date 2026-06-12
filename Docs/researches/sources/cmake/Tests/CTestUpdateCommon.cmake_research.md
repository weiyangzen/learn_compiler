# Research: sources/cmake/Tests/CTestUpdateCommon.cmake

## Purpose
collects shared update-test logic that other CTest update scenarios source during execution.

## Important APIs/Data Structures
- `function()` is used directly in this file and drives the fixture behavior.
- `execute_process()` is used directly in this file and drives the fixture behavior.
- `if()` is used directly in this file and drives the fixture behavior.
- `string()` is used directly in this file and drives the fixture behavior.
- `message()` is used directly in this file and drives the fixture behavior.
- `endif()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `endfunction()` is used directly in this file and drives the fixture behavior.
- `file()` is used directly in this file and drives the fixture behavior.
- `list()` is used directly in this file and drives the fixture behavior.
- `${ARGN}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${OUTPUT}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- The script launches an external tool, captures its outputs, and branches on the resulting exit code.
- It then scans generated files on disk to match expected strings, filenames, or structural artifacts.
- Any missing precondition or failed assertion aborts the script immediately with `FATAL_ERROR`.
- Iteration is used to apply the same check pattern across multiple inputs or generated outputs.

## Dependencies
- References sibling or external path `//Update.xml$` as an input artifact.
- References sibling or external path `/Update.xml` as an input artifact.
- References sibling or external path `[ \t]*<(${types})>[ \t]*;[ \t]*<FullName>([^<]*)</FullName>` as an input artifact.
- References sibling or external path `)
    file(STRINGS ${TOP}/${UPDATE_XML_FILE} UPDATE_XML_REVISIONS
      REGEX ` as an input artifact.
- References sibling or external path `)
  endif()

  if(MSG)
    # Provide the log file
    file(GLOB UPDATE_LOG_FILE
      ${TOP}/${build}/Testing/Temporary/LastUpdate*.log)
    if(UPDATE_LOG_FILE)
      file(READ ${UPDATE_LOG_FILE} UPDATE_LOG LIMIT ${max_update_xml_size})
      string(REPLACE ` as an input artifact.
- References sibling or external path `)
  endif()
endfunction()

#-----------------------------------------------------------------------------
# Function to create initial content.
function(create_content dir)
  file(MAKE_DIRECTORY ${TOP}/${dir})

  # An example CTest project configuration file.
  file(WRITE ${TOP}/${dir}/CTestConfig.cmake
    ` as an input artifact.
- References sibling or external path `)

  # Some other files.
  file(WRITE ${TOP}/${dir}/foo.txt ` as an input artifact.
- References sibling or external path `)
  file(WRITE ${TOP}/${dir}/bar.txt ` as an input artifact.
- References sibling or external path `)
endfunction()

#-----------------------------------------------------------------------------
# Function to update content.
function(update_content dir added_var removed_var dirs_var)
  file(APPEND ${TOP}/${dir}/foo.txt ` as an input artifact.
- References sibling or external path `)
  file(WRITE ${TOP}/${dir}/zot.txt ` as an input artifact.

## Integration Points
- This file feeds CTest behavior directly, either as configured test content or as a helper script used during dashboard-style execution.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.
- String or path matching logic can become brittle if generated output formats change.
- External command execution introduces environment dependence through path resolution, exit codes, and tool availability.

## Test/Build Signals
- Pass/fail is encoded through explicit `message(FATAL_ERROR ...)` assertions or nonzero external command results.
- The script treats on-disk artifact names and text fragments as verification signals.


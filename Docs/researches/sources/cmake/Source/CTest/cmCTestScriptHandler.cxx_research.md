# Research: sources/cmake/Source/CTest/cmCTestScriptHandler.cxx

## Purpose
This file implements CTest's `-S`/script-mode dispatcher. It creates a script-mode `cmake` instance, registers CTest-specific commands, reads or executes scripts, propagates command-line definitions, and manages in-process versus subprocess script execution.

## Important APIs/Data Structures
- `ConfigurationScripts` and `ScriptProcessScope` store queued scripts and whether each runs in the current process.
- Core methods are `AddConfigurationScript`, `ProcessHandler`, `CreateCMake`, `ReadInScript`, `ExecuteScript`, `RunConfigurationScript`, and static `RunScript`.
- `Makefile`, `GlobalGenerator`, and `CMake` are owned `unique_ptr`s comprising the temporary script-evaluation environment.

## Control Flow
- `ProcessHandler` iterates all queued scripts and ORs their return codes.
- In-process runs call `ReadInScript`, which resets the global error flag, splits `script,arg`, checks file existence, creates a CMake instance, seeds variables like `CTEST_SCRIPT_DIRECTORY`, `CTEST_EXECUTABLE_NAME`, `CTEST_CONFIGURATION_TYPE`, and `CTEST_SCRIPT_ARG`, loads `CTestScriptMode.cmake`, adds command-line `-D` definitions, and reads the target script.
- Subprocess runs call `ExecuteScript`, which builds `ctest -SR <script>` plus inherited command-line arguments except the parent's `-SR`, launches it with `cmUVProcessChain`, streams stdout/stderr, and converts process exit/exception status into an integer result.
- `CreateCMake` registers dashboard commands such as `ctest_start`, `ctest_test`, `ctest_submit`, `ctest_update`, and others into the temporary script-mode state.

## Dependencies
- Depends on `cmake`, `cmGlobalGenerator`, `cmMakefile`, `cmState`, `cmUVProcessChain`, and all command classes registered into script mode.
- Uses `cmSystemTools::SaveRestoreEnvironment` to prevent in-process script evaluation from permanently mutating the parent environment.

## Integration Points
- This is the central bridge between the `ctest -S` frontend and the CMake listfile interpreter.
- Nested scripts run through static `RunScript`, which creates a fresh handler but optionally shares recursion-depth context from a parent makefile.
- `UpdateElapsedTime` updates `CTEST_ELAPSED_TIME` for scripts that consume elapsed dashboard time dynamically.

## Risks
- In-process scripts share the current process, so command side effects and global error-flag handling must be carefully reset between scripts.
- Subprocess scripts inherit most command-line arguments automatically, which is convenient but can surprise callers if unrelated flags leak through.
- Script-mode behavior depends on `CTestScriptMode.cmake` successfully loading general platform information before user scripts run.

## Test/Build Signals
- There are clear script-level behaviors to test: `script,arg` splitting, in-process versus subprocess execution, variable seeding, propagated `-D` definitions, and `-SR` filtering for nested subprocesses.
- Verbose logging around read versus execute paths gives stable traces for functional tests.

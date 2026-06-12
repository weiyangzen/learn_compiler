# Research: sources/cmake/Tests/RunCMake/file-RPATH/Common.cmake

## Purpose
This CMake script defines or exercises the `Common` scenario in the `file-RPATH` test area. It uses commands such as `if, function, file, endfunction, execute_process` to probe one narrow behavior contract.

## Important APIs/Data Structures
Defined macros/functions: `permissions_set, permissions_check`. Primary CMake commands: `if, function, file, endfunction, execute_process, message, endif, else, set, foreach`. Key variables referenced: `f, stat_out, CMAKE_CURRENT_LIST_DIR, format, CMAKE_CURRENT_BINARY_DIR, dynamic, in, out, static, dynamic_files`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `if` and continues through `function, file, endfunction, execute_process, message` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file-RPATH`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed. Larger fixtures and logs are harder to audit and may accumulate coupled assumptions.

## Test/Build Signals
Build/test activity is implied through commands `if, function, file, endfunction, execute_process, message`. File snapshot: if(CMAKE_HOST_UNIX) function(permissions_set f) file(CHMOD ${f} FILE_PERMISSIONS OWNER_WRITE OWNER_READ OWNER_EXECUTE SETUID) endfunction()
